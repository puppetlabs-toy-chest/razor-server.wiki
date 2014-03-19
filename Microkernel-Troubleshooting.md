This page describes some issues relative to booting the microkernel.

# Could not boot /dev/mapper/live-rw does not exist

In Fedora 19, building a microkernel using the [razor-el-mk](https://github.com/puppetlabs/razor-el-mk) may yield an unbootable microkernel.  This could be because dracut configures udev to fire on loop0, but loop0 may never get created and as such the udev event may never fire.  This can be seen in the [dracut patch](http://git.kernel.org/cgit/boot/dracut/dracut.git/commit/?id=ba9368fa4fedda0f72d84f910d01d7da201405a3).

I'm not really sure how to solve this at this point because there's a long dependency chain between installing the dracut package into the microkernel chroot and the initrd creation step.  It's not clear where a good point to inject a behavior change might be.