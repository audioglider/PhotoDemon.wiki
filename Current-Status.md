I'm currently working on several new filters for the next release of PhotoDemon:

- [x] **Metallic** (a stylizing filter that simulates applying a metal sheen to image)

- [x] **Kuwahara** (an antistrophic smoothing filter, similar to Mean but preserves edges)
      [currently working fine, but I want to add some improvements and tweaks before releasing]

In-work:

- [ ] **Threshold** (similar to Photoshop's tool but with multiple auto calculation modes)  
      [need to fix some of the auto calc algorithms]

- [x] **Bilateral Smoothing** 
      [working beautifully, but the speed is extremely slow in IDE even with all my optimizations]

Next on to-do list:

- [ ] **Soft Portrait**
- [ ] **Auto Adjustments:**
      - [ ] Auto Contrast
      - [ ] Auto Color Enhance
      - [ ] Auto Tone
- [ ] **Retinex** (like the GIMP tool)

*(Tanner's comment 07 June: this link has an excellent analysis of Photoshop's various "Auto..." algorithms.  http://www.creativepro.com/article/out-of-gamut-don-t-underestimate-photoshop-s-auto-color.  It's been a big help in reverse-engineering Auto Levels - thought I'd mention it in case it was helpful.)*
 
*(Audioglider's comment 10 June: thanks, I will give it a look)*