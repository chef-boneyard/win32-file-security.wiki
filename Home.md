The win32-file-security gem is a Ruby library that both adds new methods to the core File class for Ruby, and replaces certain methods that are unimplemented on Microsoft Windows.

As the name implies, this gem will only work on Windows, and then only on Windows 7 or Windows 2008 Server, or later. Windows XP and Windows 2003 Server, or earlier is not supported. Generally speaking, once Microsoft drops support for an operating system, then so do I.

The methods overriden by this gem are:

* chown
* grpowned?
* owned?

These methods either don't work or return bogus results in core Ruby, which generally assumes Unix user/group/world style permissions. Because Windows uses Access Control Lists to handle permissions, these required redefinition.

