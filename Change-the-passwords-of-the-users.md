### spotify user
The main user **spotify**, which will run the _librespot_ application can be reached through a SSH session. The default password is also **spotify** and can be changed inside the source tree of the yocto distribution: Inside `meta-rpi-config/recipes-core/spotify/librespot-user.bb` is explained how to change the password of the user per default, but you can change it instead with `passwd` during an active session.

### root user
The root is not reachable over SSH. The default password is **librespot** and can be changed inside the source tree of the yocto distribution: `meta-rpi-config/recipes-core/images/spotypee.bb`. Inside the recipe it is explained how to change the password of the root user.