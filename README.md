# Firefox in a Bastille Jail on GhostBSD/FreeBSD (`jailfox-install`)  Working Guide

This guide shows the **exact steps** that made `jailfox-install` work on GhostBSD/FreeBSD with a properly isolated jail.  
It fixes the two common blockers:

-  *X11 can’t open display* (`missing /tmp/.X11-unix socket in the jail`)
-  *No sound / choppy video* (`no /dev/dsp*` and `/dev/dri*` inside the jail`)

 **Summary:** We bind-mount the host X11 socket into the jail, then expose audio & GPU devices via a custom devfs ruleset, and tell Bastille to use it.

---

##  Prerequisites

```sh
doas pkg install bastille git xorg firefox
```

---

##  Install jailfox

```sh
git clone https://github.com/ddowse/jailfox-install
cd jailfox-install
doas ./install.sh foxy /home/youruser/Downloads
xhost +local:
```

If you can’t open a window yet (`error: cannot open display: :0`), proceed with the **X11 socket mount** below.

---

##  Mount the X11 socket into the jail

These commands detect your Bastille prefix, add a `nullfs` mount for `/tmp/.X11-unix`, restart the jail, and launch:

```sh
JAIL=foxy
PREFIX=$(grep -E '^bastille_prefix=' /usr/local/etc/bastille/bastille.conf 2>/dev/null | sed -E 's/^bastille_prefix="([^"]*)".*/\1/')
: "${PREFIX:=/usr/local/bastille}"
JROOT="$PREFIX/jails/$JAIL/root"
FSTAB="$PREFIX/jails/$JAIL/fstab"

doas mkdir -p "$JROOT/tmp/.X11-unix"
doas sed -i '' '/\/tmp\/\.X11-unix/d' "$FSTAB"
echo "/tmp/.X11-unix  $JROOT/tmp/.X11-unix  nullfs  ro  0  0" | doas tee -a "$FSTAB"

xhost +si:localuser:root +si:localuser:$USER
doas bastille stop "$JAIL"; doas bastille start "$JAIL"
doas bastille cmd "$JAIL" ls -l /tmp/.X11-unix
env DISPLAY=:0 jailfox
```

---

##  Enable sound and GPU acceleration

Create a devfs ruleset and apply it to the jail so Firefox can access audio (`/dev/dsp*`) and GPU (`/dev/dri*`) devices.

### 1️⃣ Add `/etc/devfs.rules`

```sh
doas sh -c 'cat >/etc/devfs.rules <<EOF
[devfsrules_jailfox=1010]
add include $devfsrules_hide_all
add path null unhide
add path zero unhide
add path random unhide
add path urandom unhide
add path tty unhide
add path fd unhide
add path sndstat unhide
add path dsp* unhide
add path mixer* unhide
add path dri* unhide
add path drm* unhide
add path dri/* unhide
EOF'
```

### 2️⃣ Restart devfs and attach ruleset to the jail

```sh
doas service devfs restart
doas bastille config foxy set mount.devfs=1
doas bastille config foxy set devfs_ruleset=1010
doas bastille stop foxy
doas bastille start foxy
```

### 3️⃣ Verify devices in the jail

```sh
doas bastille cmd foxy ls -l /dev/dsp* /dev/mixer* /dev/sndstat /dev/dri
```

If you see `/dev/dsp0` and `/dev/dri/card0`, you’re good. Launch and test:

```sh
jailfox
```

---

##  Troubleshooting

| Symptom | Fix |
|----------|-----|
| `cannot open display: :0` | Ensure the `/tmp/.X11-unix` nullfs mount exists in the jail. Re-run the “Mount the X11 socket” block. Also confirm your host `$DISPLAY` is `:0` and you ran `xhost +si:localuser:root +si:localuser:$USER`. |
| No sound in jail | Re-check `/etc/devfs.rules`, restart devfs, and confirm `devfs_ruleset=1010` is applied. Verify `/dev/dsp*` and `/dev/mixer*` appear in the jail. |
| Choppy video / software rendering | Confirm `/dev/dri` exists in the jail. In Firefox `about:support`, look for “WebRender: enabled”. If not, re-check the devfs rules and that your user inside the jail is in the `video` group if needed. |
| Bastille prefix/path confusion | Use the detection snippet above to read `bastille_prefix` from `/usr/local/etc/bastille/bastille.conf`. Default is `/usr/local/bastille`. |

---

##  Why the extra steps?

Some host configs share `/tmp` with jails or use templates that already pass X11 and devices through.  
GhostBSD with stricter jail isolation does not. Therefore you must explicitly:

1. Bind-mount the X11 socket.
2. Expose audio/GPU via devfs.

---

<footer>
<p>Last updated: <span id="date"></span></p>
<p><script>document.getElementById('date').textContent = new Date().toISOString().slice(0,10);</script></p>
</footer>
