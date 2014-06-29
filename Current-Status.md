I'm currently working on several new filters for the next release of PhotoDemon:

- [x] **Metallic** (a stylizing filter that simulates applying a metal sheen to image)

- [x] **Kuwahara** (an antistrophic smoothing filter, similar to Mean but preserves edges)
      [basic method currently working fine, but stuck on modified version which allows for adjustable # of    segments]

      [Kuwahara dialog preview](http://postimg.org/image/sx1ce599f/) (regular version)

In-work:

- [x] **Threshold** (similar to Photoshop's tool but with multiple auto calculation modes)  
      [working except for hysteresis mode, may release with mode disabled for now]

      [Threshold dialog preview](http://postimg.org/image/x23fgf237/)

Next on to-do list:

- [ ] **Soft Portrait**
- [ ] **Auto Adjustments:**
      - [x] Auto Contrast (complete)
      - [x] Auto Color Enhance (complete)
      - [ ] Auto Tone
      - [ ] Auto Temperature (maybe?)
- [ ] **Retinex** (like the GIMP tool)

*(Tanner's comment 07 June: this link has an excellent analysis of Photoshop's various "Auto..." algorithms.  http://www.creativepro.com/article/out-of-gamut-don-t-underestimate-photoshop-s-auto-color.  It's been a big help in reverse-engineering Auto Levels - thought I'd mention it in case it was helpful.)*
 
*(Audioglider's comment 10 June: thanks, I will give it a look)*