### Add below statement to /usr/share/X11/xorg.conf.d/10-nvidia.conf

> Option "RegistryDwords" "EnableBrightnessControl=1;

### like
> Section "OutputClass" <br>
    Identifier "nvidia" <br>
    MatchDriver "nvidia-drm" <br>
    Driver "nvidia" <br>
    Option "AllowEmptyInitialConfiguration" <br>
    **Option "RegistryDwords" "EnableBrightnessControl=1;" ** <br>
    ModulePath "/usr/lib/x86_64-linux-gnu/nvidia/xorg" <br>
EndSection 
