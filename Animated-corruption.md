These parameters let you control the result of animated corruption.

### `-breaks (def, 0, 0-100)`
The chance that decides whether pngfucker corrupts an image or leaves it alone.  
This is useful if you want an image to have gaps in between corrupted images, hence the name (taking a break)
<p float="left">
  <img src="https://cdn.discordapp.com/attachments/901154533730828328/1012439303328116847/cioss-prebreaks.png" width="150"/>
  <img src="https://cdn.discordapp.com/attachments/901154533730828328/1012439187426918410/cioss-postbreaks.png" width="150"/>
</p>

  
#
These 3 parameters let you turn a single-frame PNG into an animated corrupted APNG!  
To enable this, set -frames and -fps to anything other than 0.  
  
### `-frames (def. 0, no actual limit)`
How many corrupted frames the APNG should have.
  
### `-fps (def. 0, no actual limit)`
How many frames per second the APNG should play.