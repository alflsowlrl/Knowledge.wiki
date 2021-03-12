### Add below statement to /usr/share/X11/xorg.conf.d/10-nvidia.conf

Option "RegistryDwords" "EnableBrightnessControl=1;

### like
`Section "OutputClass"
    Identifier "nvidia"
    MatchDriver "nvidia-drm"
    Driver "nvidia"
    Option "AllowEmptyInitialConfiguration"
    Option "RegistryDwords" "EnableBrightnessControl=1;" # Add this
    ModulePath "/usr/lib/x86_64-linux-gnu/nvidia/xorg"
EndSection`
