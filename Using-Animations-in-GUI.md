## Types of animations
Currently there are:
```YAML
- "CURTAIN"
- "WAVE"
- "UNSOLVE"
- "DISSOLVE"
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