# Description

Snowfall.js is designed to be largely config free if you want it to be, however you are able to make changes to change the properties of the snow, etc either as a one-off with a config object or, if you like, while the application is running.

# Contents 

* [Configure everything at Startup](#configure-everything-at-startup)
  * [Configure](#configure)
* [Configure individual properties while Running ](#configure-individual-properties-while-running)
  * [Background](#background)
  * [Snowflakes](#snowflakes)
  * [Waves](#waves)
  * [Gravity](#gravity)
  * [Wind](#wind)

# Configure everything at Startup
## Configure

```js
// config: An object full of configuration settings
snowfall.start(config)
```

The following is the layout of the expected Config object 
```js 
{
  bg, // String, a colour represented in Hexadecimal 
  primary, // String, a colour represented in Hexadecimal 
  secondary, // String, a colour represented in Hexadecimal 
  density, // Integer 
  wave: {
    frequency, // Float
    amplitude // Float 
  },
  gravity: {
    angle, // Integer, the angle gravity is pulling in Degrees 
    strength // Float
  },
  wind: {
    angle, // Integer, the angle gravity is pulling in Degrees 
    strength // Float 
  }
}
```

# Configure individual properties while Running 
## Background

### Change the background colour 

```js
// colour: A string representing a Hexadecimal colour value. 
//         e.g. '#232323'
snowfall.setBackground(colour)
```

## Snowflakes

### Change the foreground snowflake colour

```js
// colour: A string representing a Hexadecimal colour value. 
//         e.g. '#232323'
snowfall.setPrimary(colour)
```

### Change the background snowflake colour 

```js
// colour: A string representing a Hexadecimal colour value. 
//         e.g. '#232323'
snowfall.setSecondary(colour)
```

### Change the density of the snowflakes 
```js
// num: An Integer representing the required density of snowflakes 
snowfall.setDensity(num)
```

## Waves
### Change the Amplitude of the waves
```js
// amplitude: A Float representing the amplitude of the Wave the snowflakes follow 
snowfall.setAmplitude(amplitude)
```

### Change the Frequency of the waves 
```js
// frequency: A Float representing the Amplitude of the Wave the snowflakes follow 
snowfall.setFrequency(frequency)
```

## Gravity
### Set the Angle and Strength of Gravity 
```js
// angle: A Float representing the angle of Gravity, in Degrees
// strength: A Float representing the strength of Gravity 
snowfall.setGravity(angle, strength)
```

## Wind 
### Set the Angle and Strength of the Wind 
```js
// angle: A Float representing the angle of Gravity, in Degrees
// strength: A Float representing the strength of Gravity 
snowfall.setWind(angle, strength)
```