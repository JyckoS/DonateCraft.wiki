## Types of animations
Currently there are:
```YAML
- "CURTAIN"
- "WAVE"
- "UNSOLVE"
- "DISSOLVE"
```

## Colors
Animations uses colors. By default there are 8 pre-made colors:
```YAML
- RED # Red, Orange, Yellow (3)
- GREEN # Green, Lime, Lime (3)
- BLUE # Blue, Light blue, Cyan (3)
- BLACK # Black, Gray, White (3)
- PURPLE # Purple, Magenta, Pink (3)
- DARK # Gray, light gray, white
- VIOLET # Blue, Purple, Magenta
- SKY # Light Blue, Cyan, White
```
## Usage
In your animations.yml file or a file you would normally do this:
```YAML
animations: #Important
  youranimation_wave_blue: #ID
    type: WAVE
    color: RED # Color of your animation
    start: 0 #Special data tag for Wave animation. Starts wave at specific slot of GUI. remove to set 0

gui:
 your_gui:
   title: "Azazel Shop"
   size: 36
   animation: youranimation_wave_blue #Set animation as your animation
   items:
     0: SOMEITEM
```