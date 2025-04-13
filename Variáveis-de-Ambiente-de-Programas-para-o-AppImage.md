Alguns programas possuem variáveis de ambiente específicas que ajudam na
criação do AppImage. A seguir, será disponibilizado alguma dessas variáveis. 

### 🎼 Audacity

```bash
export AUDACITY_PATH="${AUDACITY_PATH}:${APPDIR}/share/audacity"
export AUDACITY_MODULES_PATH="${AUDACITY_MODULES_PATH}:${APPDIR}/lib/modules"
export UBUNTU_MENUPROXY=0
```

### 🎨 Gimp 2 e 3

```bash
export BABL_PATH="${APPDIR}/usr/lib/babl-0.1"
export GEGL_PATH="${APPDIR}/usr/lib/gegl-0.4"

export GIMP2_PLUGINDIR="${APPDIR}/usr/lib/gimp/2.0"
export GIMP2_DATADIR="${APPDIR}/usr/share/gimp/2.0"
export GIMP2_LOCALEDIR="${APPDIR}/usr/share/locale"
export GIMP2_SYSCONFDIR="${APPDIR}/usr/etc/gimp/2.0"

export GIMP3_PLUGINDIR="${APPDIR}/usr/lib/gimp/3.0"
export GIMP3_DATADIR="${APPDIR}/usr/share/gimp/3.0"
export GIMP3_LOCALEDIR="${APPDIR}/usr/share/locale"
export GIMP3_SYSCONFDIR="${APPDIR}/usr/etc/gimp/3.0"
```

### 🎥 OBS Studio

```bash
export OBS_PLUGINS_PATH="${APPDIR}/usr/lib/obs-plugins"
export OBS_PLUGINS_DATA_PATH="${APPDIR}/usr/share/obs/obs-plugins"
export VST_PATH="${APPDIR}/usr/lib/vst"
```

### 🎬 VLC

```bash
export VLC_DATA_PATH="${APPDIR}/usr/share/vlc"
export VLC_PLUGIN_PATH="${APPDIR}/usr/lib/vlc/plugins"
```

### 🔗 Links Externos

- 📌 [GTK - 4.0: Running and debugging GTK Applications](https://docs.gtk.org/gtk4/running.html#environment-variables)
- 📌 [Libre Office - Development/Environment variables](https://wiki.documentfoundation.org/Development/Environment_variables)
- 📌 [MPV - ENVIRONMENT VARIABLES](https://github.com/mpv-player/mpv/blob/master/DOCS/man/mpv.rst#environment-variables)
- 📌 [Python - Command line and environment](https://docs.python.org/3/using/cmdline.html#environment-variables)
