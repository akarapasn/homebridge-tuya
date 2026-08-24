# Home app screenshots — what a HeaterCooler does and does not offer

Evidence for [homebridge-tuya#53](https://github.com/homebridge-plugins/homebridge-tuya/pull/53),
where the maintainer asked whether `RotationSpeed` really is absent from the Home app on a
HeaterCooler service. Device: Daikin **WiFiKit-II-DK**, Tuya protocol 3.5, `category: kt`.

At the time these were taken the accessory reported, on the HeaterCooler service:

```
Rotation Speed = 4     (present, correct)
Swing Mode     = 1     (present, correct)
```

## 01-heatercooler-control-view.jpg

The air conditioner's control view, **with the unit on** — note "4 On" under the title.
Contents: the temperature dial, the mode selector ("Cool"), and tiles for the accessory's
*other* services. No blower-speed slider and no swing control belonging to the HeaterCooler
itself, despite both characteristics being live on it.

The "on" state matters: the Home app hides controls for an accessory that is off, so a
screenshot of a powered-down unit would prove nothing.

## 02-extra-service-tiles.jpg

The tiles from the same view, closer. Left is the `Fanv2` "Fan Speed" tile added by #53 — its
slider is at a low setting and it works. Right and below are the two `Switch` services, one per
swing axis, labelled by `ConfiguredName`. These three are the only way to reach the blower speed
and the louvres from the Home app on this device.

## 03-accessory-detail-view.jpg

The accessory detail view, listing every service: the air conditioner, its temperature sensor,
Fan Speed, and both swing switches. Taken at a different time, with the unit **off** — hence
"Air Conditioner Off" and "Fan Speed Off". Included to show the service layout, not the
control-visibility argument; screenshot 01 is the one that carries that.
