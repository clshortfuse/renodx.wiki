*This page is a WIP, just writing up something to get the wiki going*

Hue Correction is probably the savior of most RenoDX mods. When we feed a game's `untonemapped` image to the tonemapper, colors might start to go all over the place. Especially if the game has no tonemapper, and all we have to work with is `untonemapped`.

Below is an example from Atelier Sophie 1, where without hue correction bright oranges become carrot colored:

- No Hue Correction -- Carrot (wrong color)
![sophie1 carrot](https://github.com/user-attachments/assets/17ae4082-dca4-40dc-ad04-bd5ce6a8545b)

- Reinhard -- Good
![sophie1 reinhard](https://github.com/user-attachments/assets/5ccc2654-8664-422c-9bec-a4cdc08a4824)


Adding Hue Correction to your project is only a few lines, and there is almost no downside.

For example the simplest way to add Reinhard would be adding these 3 lines to your config builder:
```cpp
    config.hue_correction_type = renodx::tonemap::config::hue_correction_type::CUSTOM;
    config.hue_correction_color = lerp(
      untonemapped,
      renodx::tonemap::Reinhard(untonemapped),
      1.f);
    config.hue_correction_strength = 1.f;
```

You can go a step further and add a slider in addon.cpp to control the lerp's strength (default to 1.f).

We got multiple tonemappers we can use for Hue Correction:

`renodx::tonemap::Reinhard(untonemapped)`

`renodx::tonemap::uncharted2::BT709(untonemapped)`

-- Add more later --

If you cant settle on a form of Hue Correction, you can always have multiple in your mod!
For example Atelier Sophie 1 has a slider that lets the user select either no hue correction, Reinhard, or Uncharted II

Example code: <https://github.com/marat569/renodx/blob/2f9f9f95283749023f18fa70a38a4f371d26ffd4/src/games/sophie1/tonemapper.hlsl#L42>

As for the slider in addon.cpp: https://github.com/marat569/renodx/blob/2f9f9f95283749023f18fa70a38a4f371d26ffd4/src/games/sophie1/addon.cpp#L88
