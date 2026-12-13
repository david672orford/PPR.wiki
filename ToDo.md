This is the master TODO list for PPR.  It is no longer kept in the source directory or distributed with the source code.

## For PPR 1.5x



* Integrate bug fixes from 2.0 (ongoing)
<br><br>
* Integrate IPP server improvements from 2.0 (tried, not practical)

## For PPR 2.X



* ppr-panel: fix so presents a popup error message if pprd isn't running
<br><br>
* Verify the FSS and Debian Policy complience of the Debian package.

* Implement the new input filter, output filtering class design [NewPS2PS](NewPS2PS) filtering scheme to remove the [PostScript](PostScript) filtering smarts from ppr and pprdrv so that they can be used to filter incoming and outgoing IPP jobs too
<br><br>
* Make a stripped-down GtkEmbed or Mozilla chrome Mozilla browser or make a stripped-down browser with the Mozilla [ActiveX](ActiveX) control

* Finish the IPP server (making good progress here)
<br><br>
* Finish support for automatic driver download in Samba 2.2.x and 3.x.

* Fix Dillo caching problem when deleting printer in the web interface.  It may be necessary to emit an header to say that certain CGI output is not cacheable.  It is probably that Dillo is exposing a bug by not having a workaround for buggy sites.
<br><br>
* Implement PPD file installable options handling in pprdrv.  (priority: low)

* Implement -F switch sorting in pprdrv.
<br><br>
* Add code to convert command line option value strings and DSC text fields to UTF-8.

* Support banner page "news" messages.
<br><br>
* pprdrv: separate output of RIP from output of the printer and the interface so that, for example, "ERROR:" messages from smbclient won't be falsely ascribed to CUPS.  (Though this problem has been fixed in interfaces/smb.tcl.)

* Stop printer control refresh during scrolling of alerts window

## For PPR 2.X Documentation



* refman: describe editps.conf and editps system
<br><br>
* pprhack: explain meaning of !!! in source code

* refman: describe pagesizes.conf
<br><br>
* refman: describe pserrors.conf

* refman: describe lwstatus.conf, pjlstatus.conf
<br><br>
* pprhack: describe the "Userparams:" printer configuration line

* pprhack: describe the "LimitPages:" printer configuration line
<br><br>
* pprhack: describe the "LimitKilobytes:" printer configuration line

* refman: finish ppr-followme(1) manpage
<br><br>
* refman: describe mfmodes.conf

* pprdoc: discard obsolete material and move remaining material into other documents
