These parameters let you control the result of animated corruption.

# `-randshift (def. 0, any number above 0)`
This adds randomness to `-shift`! `-shift` doesn't need to be non-zero for this to work.  

# `-breaks (def, 0, 0-100)`
The chance that decides whether pngfucker corrupts a frame of an animated image, or leaves it alone.  
This is useful if you want an image to have gaps in between corrupted images, hence the name (taking a break)

| Original | Without `-breaks` | `-breaks 50` |
| :------: | :---------------: | :----------: |
| ![original](https://cdn.discordapp.com/attachments/901154533730828328/1012441498308059216/cioss.png) | ![without](https://cdn.discordapp.com/attachments/901154533730828328/1012439303328116847/cioss-prebreaks.png) | ![with](https://cdn.discordapp.com/attachments/901154533730828328/1012439187426918410/cioss-postbreaks.png) |

#2: `node pngfucker.js -input cioss.png -frames 30 -fps 10 -crunch 60 -seed 100 -splits 1 -regions 0 -shift -1 -div 1 -blackbg 1 -rmin -10 -rmax -8 -randshift 1`  
#3: `node pngfucker.js -input cioss.png -frames 30 -fps 10 -crunch 60 -seed 100 -splits 1 -regions 0 -shift -1 -div 1 -blackbg 1 -rmin -10 -rmax -8 -randshift 1 -breaks 50`
  
#
These 2 parameters let you turn a single-frame PNG into an animated corrupted APNG!  
To enable this, set -frames and -fps to anything other than 0.  
These won't work for APNG inputs, only for single-frame PNGs!
  
# `-frames (def. 0, no actual limit)`
How many corrupted frames the APNG should have.
  
# `-fps (def. 0, no actual limit)`
How many frames per second the APNG should play.