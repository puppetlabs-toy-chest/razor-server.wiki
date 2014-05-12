# About Windows Install Support

Currently, Razor's Windows support is *ALPHA* quality.  This means it's buggy, missing features, and generally favors debugging over automation in error handling.  The purpose of the current release is to get real world experience with Windows installation automation, and to discover the missing features required to truly support the Windows world.

For licensing reasons, you will need to have your own copies of Windows available: both the installer content, and the [Windows Assessment and Deployment](http://msdn.microsoft.com/en-us/library/windows/hardware/hh825486.aspx) toolkit, containing the Windows PE environment used to automate the Windows installer.

The Windows installer support has been testing with:
 * WinPE 4 amd64 built on Windows 8.0 amd64
 * VMWare Fusion VM
 * Windows 8 Professional installed to VM

# WARNING

WinPE 5, shipped with Windows 8.1 and the latest ADK, is not yet supported by wimboot.  [As of 2013-11-15 this problem is understood by the upstream developers](http://lists.ipxe.org/pipermail/ipxe-devel/2013-November/002936.html) and a fix should shortly be available.  Once that is released upstream we will upgrade our installer to support it.

# Getting Started
Right now it is assumed that your DHCP server and your Razor server are on the same IP address, or that you forward HTTP on port 8080 from the DHCP server to the Razor server. If your DHCP server and Razor server are not on the same IP Address, you must hard code the IP Address or FQDN in the razor-client.ps1 file, before building your WinPE image.

# Setting up for Windows installation

Getting Windows installable is a multi-step process: licensing on Windows PE requires that you build your own custom WinPE WIM image containing our scripts, as we cannot redistribute a pre-built image.  The first stage is to build your own WinPE image suitable for use with Razor:

1. Install the [Windows Assessment and Deployment](http://msdn.microsoft.com/en-us/library/windows/hardware/hh825486.aspx) *IN THE DEFAULT LOCATION*.  Sadly, my scripts couldn't detect a custom install location at all, so they have hard coded paths. 
2. Copy the `build-winpe` directory content to a Windows machine.  (I used Windows 8 Professional, but anything the ADK runs on should theoretically work fine.)
3. Change into that directory.  (I used `c:\build`, but anything should be good.)
4. Run `powershell -executionpolicy bypass -noninteractive -file build-razor-winpe.ps1` to run the build script.

This will take some time.  Quite some time.  It will eventually output an image matching `razor-winpe\*.wim` under the current working directory.  This is your custom WinPE image with the required components to work with the Razor server.

### Create Repo
Next, create the repository from your Windows installer.  This is done in the usual way; unfortunately, I found that my Windows DVD image triggered a bug in `libarchive` that prevented unpacking.  To fix that I created the repo with a dummy image, then used `7zip` to unpack the Windows ISO image without going through libarchive.  This took advantage of my knowledge that this is not going to be noticed by Razor, and that is unlikely to change before that bug is addressed.

To work around the incompatibility between some (but not all) Windows DVD images, and the `libarchive` code used in Razor to unpack them, perform the following steps:

1. Have a normal installation of Razor ready to go, up to the point that you are ready to create the Windows repository. Make sure this is working correctly, e.g., by creating a repository with a Linux CD or DVD image.
2. If desired, verify that your Windows DVD or CD image actually requires this effort, by trying to create a repository using it. The Razor system will emit log messages indicating that the task of unpacking the repository has been pushed into the background. If you do this, it will be necessary to delete the repository if unpacking fails. (The logs show that unpacking needs to be retried.)
3. Assuming that it failed, substitute a working CD or DVD image, such as a linux CD or DVD, for the Windows image in your repository creation. (The one you verified worked in step one.) Keep the rest of the details (name it "windows whatever", etc, etc) the same.
4. Delete all the files inside the "windows" repository you just created. This will be under the configured ISO root, named in a similar fashion to the repository name. It should hopefully be clear which directory is which. DO NOT DELETE THE REPOSITORY DIRECTORY, JUST THE CONTENT OF THE DIRECTORY!
5. Install the `p7zip` or `p7zip-full` package for your platform, with ISO image support.
6. Use `7z x .../windows.iso` to unpack the Windows image into the repository you just cleared out.
7. Test Windows.

Alternately, at step five you can use any mechanism that allows you access to the content of the image. For example, you could mount the CD or DVD image using the standard mount(1) Linux command, and then use cp(1) to copy the files into the repository, or you could use another tool than 7zip to extract the content of the image.

It is absolutely not required to use 7zip. This may not be the easiest tool to advise users to access, especially as I don't know what the correct package name for ISO support is on all platforms, or even if it is available. (eg: it varies, and some distributions only put it in a variant package.)

Finally, copy the WinPE Wim you created early to the root of your repo (by default /var/lib/razor/repo-store/<repo name>) and rename it to razor-winpe.wim

### Create SMB Share

Next, configure a SMB server on the Razor server, exporting the Razor repositories.  This is necessary as the WinPE environment can't use an HTTP source for installation, and neither can the Windows 8 installer software.

This is a fairly simple share: allow anonymous access, call it `razor`, and point it to your repo store root.  (eg: the one from your config.yaml file.)  Mine looks like this:

<pre>
[razor]
  comment   = Windows Installers
  # this is, by default, under /var/lib/razor/repo-store/
  path      = /var/lib/razor/repo-store/
  guest ok  = yes
  writable  = no
  browsable = yes
</pre>

You may also have to set your smb server to "share" level security

<pre>
[global]
  security = share
</pre>

### Create razor policies

Finally, create your policies, etc, as normal.  I used a noop broker, but it doesn't matter what you bind it to -- the current installer does not do any broker stuff after the first boot.  (Known missing feature; that will be implemented in a bit.)


# Using Windows installation

Once you have policies, automatic installation should just work™ if your policy binds a node.  You should watch the console -- error handling favours "drop to a cmd prompt" -- while testing it out.