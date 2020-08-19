Below are a set of quick instructions to build your own ISO.<br>
For a more detailed documentation of the project, see the official [documentation](#).

# Building your own ISO

### Step 1: Setup archiso

The best thing you can do, is follow the official documentation for [archiso](https://wiki.archlinux.org/index.php/archiso) on Arch Linux Wiki.<br>
But the gist is this:

    $ mkdir -p ./archiso
    $ cd ./archiso
    $ cp -r /usr/share/archiso/configs/releng/* ./

### Step 2: Updated `pacman.conf` in build environment.

We need to update the `pacman.conf` for the **build** environment.<br>
The addition will be a custom mirror pointing towards [archlife](https://archlinux.life).

    [archlife]
    Server = https://archlinux.life/$repo/os/$arch
    SigLevel = Optional TrustAll

### Step 3: Add packages to `packages.x86_64`

    archinstall-gui
    mesa
    xf86-video-fbdev
    xf86-video-vesa
    xf86-video-vmware

`archinstall-gui` is packaged in the `archlife` mirror.<br>
The other packages are fully optional but dependent on what graphics environment you intend to run the installer on.<br>
This examples simply packages the most common one, VMWare, VirtualBox, Quemu/KVM is tested and appears to be working flawlessly with these packages.

### Step 4: Create a skel `.zprofile` for autolaunch

While standing in the `archiso` folder, create and add the following:

    $ mkdir -p ./airootfs/etc/skel
    $ cat <<\EOF >> ./airootfs/etc/skel/.zprofile
    [[ -z $DISPLAY && $XDG_VTNR -eq 1 ]] && sh -c "startx /usr/bin/archinstall-gui"
    EOF

This will auto launch the `archinstall-gui`.<br>

This is the same setup you'll find on [https://archlinux.life](https://archlinux.life/).

### Step 5: Enable auto-start of the `archinstall-gui.service`.

    # cat <<\EOF >> ./airootfs/root/customize_airootfs.sh
    systemctl enable archinstall-gui.service
    EOF

This is subject to change soon as `customize_airootfs.sh` is going away.