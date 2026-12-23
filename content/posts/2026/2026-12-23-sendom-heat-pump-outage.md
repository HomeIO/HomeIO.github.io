---
title: "31 Hours Without the Heat Pump: What Kept a Sendom House Warm?"
linkTitle: "31 hours without the heat pump in a Sendom house"
date: 2026-12-23
draft: false
tags: ["energy", "hvac", "thermal-modeling", "home-assistant", "sendom", "measurement", "ventilation"]
topics: ["energy", "home-automation"]
description: "One phase failed for 36 minutes. The heating stayed off for 31 hours. Home Assistant recorded enough to separate the heat from appliances, the sun and the building itself, and to see what happened when the water started moving again."
finding: "The living room lost 1.1 °C in 31 hours. The energy balance suggests that electrical appliances supplied more heat than the building released from storage."
math: true
---

Five hours after the heating stopped, the living room was **warmer** than when it stopped. The thermometer had gone from 22.6 to 23.4 °C. After a full day it read 22.5 °C.

Nobody had planned a heating test. A fault on one phase of the electricity supply interrupted communication with the outdoor unit of a Panasonic heat pump. The voltage came back after 36 minutes. The heat pump stayed off. By the time the homeowner noticed and switched it back on, the water in the floor had been sitting still for **31 hours and 16 minutes**.

My first thought on seeing the temperature trace was that the insulation must be doing a very good job. Then I checked the electricity meter. During those 31 hours the house had used **27.06 kWh**. Where did all that energy go?

## A 36-minute fault and a 31-hour stop

This is the two-storey [Sendom](https://sendomsmart.pl/) timber-frame prefab from the earlier thermal modelling and summer cooling articles. The upper floor is a habitable attic. The two levels measure about **140 m² at floor level**, with **about 110 m² of usable floor area** once the sloping ceilings are taken into account.

Home Assistant recorded the fault from several angles. A voltage sensor on a lighting circuit went from 225 to 38 V in five seconds and later read as low as 23 V. Another circuit stayed near 230 V. The first low reading, the circulation pump reaching zero speed and the heat pump reporting −20 °C outdoors all happened within 20 seconds of one another.

![Voltage on two circuits and the conflicting outdoor temperatures during the first 43 minutes. One circuit drops to a few tens of volts while the independent outdoor probe stays near 5 °C.](/img/posts/sendom-heat-pump-outage/fault.png)

The independent outdoor thermometer read **5.2 °C before the fault and 5.1 °C at restoration**. The heat pump's water target jumped from 28 to 35 °C along with the bad outdoor reading. About a minute after the voltage settled, the controller was reporting 5 °C outdoors and a 28 °C target again. The circulator still read zero.

That last detail distinguishes a dead data link from a stopped heating system. The controller continued to report zero power for both space heating and domestic hot water. The flow meter sat at its apparent idle reading of 0.13 L/min, down from about 9 L/min. The split air conditioners remained off. This was a useful stretch of data: the heating had stopped, but the logging hadn't.

## How much did the rooms cool?

Outdoor temperature fell from about 5 to 3 °C. The table uses the last sensor reading available at each boundary, not the lowest temperature reached in between.

| Room (°C) | 0 h | 24 h | 31¼ h | Δ |
|---|---:|---:|---:|---:|
| Living room | 22.6 | 22.5 | 21.5 | −1.1 °C |
| Kitchen | 22.8 | 22.2 | 21.6 | −1.2 °C |
| Bedroom A | 21.9 | 21.4 | 20.8 | −1.1 °C |
| Bedroom B | 21.7 | 20.9 | 20.7 | −1.0 °C |
| Bathroom | 24.4 | 22.4 | 22.8 | −1.6 °C |
| Office A | 26.2 | 24.2 | 23.2 | −3.0 °C |
| Office B | 21.6 | 19.6 | 19.8 | −1.8 °C |

![Three room thermometers during the stop. The living room first climbs to 23.5 °C, drops to 21.5 °C and warms again before the 24-hour mark. Both bedrooms finish just below 21 °C.](/img/posts/sendom-heat-pump-outage/rooms.png)

The dashed line is the trap. If the experiment had ended there, the living room would have lost just 0.1 °C. Yet it had already cooled to 21.5 °C and warmed again. Office B briefly fell to 14.6 °C and rebounded while the heating was still off. A room thermometer can change much faster than the walls around it.

For the whole house I used the relative heat capacities of the six zones from the earlier Julia model. The kitchen belongs to the living zone, so its thermometer doesn't get a second vote. The weighted indoor temperature fell from **22.85 to 21.43 °C**, a drop of 1.42 K. A kelvin and a degree Celsius are the same size for a temperature difference.

## The electric heater nobody switched on

The grid meter recorded 26.38 kWh of net imports. The inverter supplied another 0.675 kWh. Adding signed grid energy to generation gives the total load, **866 W on average**. The smart plugs explain parts of that total; adding them to it would count the same electricity twice. Only 0.094 kWh of the grid reading came from the period of abnormal voltage, when the meter is least trustworthy.

| Electrical load | Metered energy | Share counted as indoor sensible heat |
|---|---:|---:|
| Two workstations, media and networking | 11.91 kWh | 100% |
| Washing machine | 3.12 kWh | 27% |
| Dishwasher | 2.29 kWh | 30% |
| Clothes dryer | 2.11 kWh | 13.5–100% |
| Oven | 1.23 kWh | 72% |
| AC standby | 0.38 kWh | 0% |
| Other loads, by subtraction | 6.02 kWh | 0–100% |

One workstation alone used **9.29 kWh**, equivalent to a 297 W heater running throughout the stop. A dishwasher is different. Warm water goes down the drain, and some energy goes into evaporating water rather than warming the room.

For the oven, washer, dishwasher and low dryer case I multiplied the internal-gain fractions in [ANSI/RESNET/ICC 301-2022](https://www.resnet.us/wp-content/uploads/ANSIRESNETICC301-2022_resnetpblshd.pdf) by their sensible shares. For example, 30% × 90% gives 27% for the washer. These are modelling assumptions, not measurements of the drain temperature. I varied the dryer from the vented benchmark to full indoor dissipation and deliberately tried both extremes for the unassigned load.

That gives **14.61–22.46 kWh of heat**, or a continuous **467–718 W**. I used the midpoint, 18.53 kWh, for the main calculation.

## The restart: what was the bedroom sensor measuring?

When circulation resumed, the tank had cooled from 47 to 39 °C. The heat pump gave it priority. The two split units started about two minutes after circulation resumed, and the Panasonic started heating domestic water a minute later.

![Sensor readings and electrical power after circulation resumed. Shading marks when the Bedroom B split blew directly at the sensor. Floor heating started at minute 51. After the split switched off at minute 198, the reading fell towards 22.5 °C.](/img/posts/sendom-heat-pump-outage/restart.png)

The tank was back at 47 °C after about 48 minutes. At the valve change the controller attributed 1,600 W to space heating for just five seconds. The R analysis requires at least a minute of continuous heating power to count a start. The first sustained cycle began **50 minutes and 41 seconds** after circulation resumed.

By then the living room sensor had gone from 21.5 to 23.1 °C. Bedroom A, with its split off, still read 20.8 °C. The biggest jump was in Bedroom B: **the sensor went from 20.7 to 24.7 °C**. Did the room really warm up by four degrees in less than an hour?

The sensor is **2.2 m above the floor**, level with the indoor unit. The split blew warm air across the room straight at it. That jump tells us the split was delivering heat, not how warm the room was at bed height.

The useful comparison starts **after the split switched off**, 3 hours and 18 minutes after circulation resumed. The sensor still read 24.5 °C after 17 minutes, then 23.5 °C after 53 minutes, 22.7 °C after 1 hour 53 minutes and 22.5 °C after 2 hours 52 minutes. By then the reading was **1.8 °C above its pre-start value**. That's a better indication of the warmth left in the room, though still at 2.2 m. The floor heating was running in cycles by then, so we can't assign that rise to the split alone.

In the first 16½ hours after circulation resumed, the electricity meters recorded 3.11 kWh for space heating, 1.04 kWh for hot water and 2.66 kWh for the splits. The room-heater hours counter didn't advance. **6.81 kWh was the total electrical use of those systems in that window**, not the extra cost of the interruption. The latter would require knowing what they would have used without the fault.

## Why a 4.75 °C colder return doesn't mean a 4.75 °C colder floor

Space heating restarted with the heating curve set 1 °C below its reference. I compared earlier cycles that started at the same outdoor temperature (+3 °C), both with and without that adjustment.

| Cycle | Prior −1 °C | Prior 0 °C | New −1 °C |
|---|---:|---:|---:|
| Cycles | 6 | 8 | 1 |
| Zone water target | 29 °C | 30 °C | 29 °C |
| Return water | 25.50 °C | 26.00 °C | **20.75 °C** |
| Duration | 18.0 min | 29.9 min | 28.5 min |
| Electricity | 0.210 kWh | 0.264 kWh | 0.408 kWh |

The two earlier columns are medians. At −1 °C the previous returns ranged from 25 to 25.5 °C. Two of those six cycles lasted only about three minutes. The closest earlier start **immediately after hot water**, at the same target and offset but +2 °C outdoors, had a return of 23.25 °C. Against that single comparison the gap shrinks to 2.5 °C. The order in which the valves and pumps operate matters.

To measure heat entering the water, I needed a different temperature difference: **supply minus return at the same instant**. I combined the change times of the flow meter and both thermometers, held each reading until the next report and summed the signed energy of the intervals:

$$
Q_{\rm water} = \frac{\rho c_p}{3.6\times10^6}\sum_i V_i(T_{s,i}-T_{r,i}).
$$

Here \(V_i\) is the litres pumped in interval \(i\), not the system volume. I assumed water near 25 °C: 0.997 kg/L and 4,180 J/(kg·K). The denominator converts joules to kWh. A glycol mixture would change the result. See the [Home Energy Model emitter equations](https://assets.publishing.service.gov.uk/media/69a6cc532e1f4fbda42521f9/hem-tp-16-heat-emitters.pdf) and [water property tables](https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir5078.pdf).

![Supply and return during the first heating cycle, above the cumulative heat added to the water. The return reaches 25.5 °C after 10 minutes 40 seconds, at 1.32 kWh.](/img/posts/sendom-heat-pump-outage/water.png)

It took **10 minutes and 40 seconds** for the return to reach 25.5 °C. By then the heat pump had drawn 0.263 kWh of electricity and added **1.32 kWh of heat** to the water. Its own production channel gave 1.31 kWh. Over the whole cycle the two estimates were 2.13 and 2.10 kWh, compared with a median 0.99 kWh of heat for the six earlier starts. The controller may use the same probes, so this checks the arithmetic better than it checks sensor accuracy.

The heat pump feeds the floor directly, without a buffer tank or hydraulic separator. From the valve switching back to the floor until the compressor started, the circulator moved 49.4 litres. It moved another 163.0 litres before the return reached 25.5 °C. That's **212.5 litres of throughput**, using the unrounded figures. With parallel loops, some water can come back twice before the slowest loop has returned it once.

How much water is actually in the system? The homeowner remembers buying either 40 or 50 five-litre containers of distilled water for commissioning. Four were left over. That accounts for **180 or 230 litres** from the containers. Some water was lost later, and the original fill also included the heat pump and connecting pipes. Neither the container count nor a normal pressure reading tells us the volume in the floor loops today.

### How much heat fits in the floor?

For a uniform temperature change the calculation is simply \(Q=mc_p\Delta T\).

* **Water:** 180 L would store 0.208 kWh/K and 230 L would store 0.266 kWh/K. Raising the *average* temperature of those volumes by 4.75 K would take 0.99 or 1.26 kWh respectively. We measured the return, not that average.
* **Screed:** suppose 6 cm covers the full 140 m². Using 2,170 kg/m³ and 800 J/(kg·K) for mortar from [this radiant floor study, Table 2](https://www.mdpi.com/1996-1944/15/3/1015), that is 18.2 tonnes and **4.05 kWh/K**. The thickness and coverage are examples, not construction records.

A uniform 4.75 K rise in that screed would take **19.2 kWh**. Even if all 1.32 kWh went straight into the screed, its mean temperature would rise by only **0.33 °C**. That is why the return can look ordinary again long before the floor has recovered. The water and screed figures are scale comparisons, not extra stores to add on top of the fitted house capacity.

## Working backwards from the cooling curve

One cooling period gives one equation with two unknowns. A house with large losses and a lot of stored heat can cool at the same rate as a better insulated house with less storage. I needed a second period in which the sign of the temperature change reversed.

I used four complete days before the fault when the heat pump was working and the splits were off. I kept another, colder, 48 hours out of the fit. In both heated periods I counted the heat pump's **thermal output** only when the valve was on space heating and the heating channel was active. Its electrical consumption was removed from appliance gains. Hot water production isn't space heating.

Three inputs are less certain than the electricity readings:

* **Sun.** The window model uses orientation, solar radiation and recorded shutter positions. I integrated its whole-house output once, without adding the roof windows again. It gave 3.30 kWh during the stop. PV electricity is a separate flow. Clouds and manual shading are reasons to vary the window estimate.
* **People.** Three CO₂ sensors were above 800 ppm for 97% of the combined sensor-hours during the stop. That supports occupancy but cannot count people. I assumed an average of two adult equivalents at 75 W of sensible heat each, between sleeping and sitting quietly in [the HEM occupancy tables](https://assets.publishing.service.gov.uk/media/69c29c5bd588c92c483e4c98/hemfhs-tp-02-fhs-occupancy-assumptions.pdf). That gives 4.69 kWh.
* **Ventilation.** I used the six-zone model's ventilation coefficients and fitted 82.8% heat recovery. Window and terrace contacts recorded about 42 minutes open. In the affected zone I bypassed recovery and used three times the nominal air exchange while open. That gave 3.49 kWh for normal ventilation and 0.25 kWh extra for openings. The contacts don't measure airflow. Missed openings and errors in this estimate end up in the remaining loss term.

### Two equations, two unknowns

Let \(D\) be the accumulated indoor–outdoor difference in kelvin-hours, and \(\Delta T\) the final minus initial weighted indoor temperature. Let \(G\) be all heat inputs, \(V\) the estimated ventilation loss, \(H\) the remaining loss coefficient in W/K and \(C\) the effective heat capacity in kWh/K. The integrated heat balance is

$$
G-V = H D / 1000 + C\Delta T.
$$

During the stop, \(D\) was 572 K·h: an average difference of 18.3 K over 31.26 hours. For the temperature integral I bridged missed weather-station updates with interpolation after 70 minutes. The longest gap across the three periods was just over two hours. I didn't use the heat pump's outdoor reading during the fault.

| Energy balance | Pump off | Heating on | Held out |
|---|---:|---:|---:|
| Duration, hours | 31.26 | 96 | 48 |
| Indoor–outdoor difference, K·h | 572 | 1,966 | 1,046 |
| Change indoors, K | −1.425 | +0.649 | +0.263 |
| Space heat, kWh | 0 | 68.87 | 47.55 |
| Appliances, kWh | 18.53 | 47.17 | 22.65 |
| Sun, kWh | 3.30 | 25.08 | 6.71 |
| People, kWh | 4.69 | 14.40 | 7.20 |
| Ventilation loss, kWh | 3.74 | 12.14 | 9.41 |

Solving the first two columns gives **69.1 W/K** for the remaining losses, including the ground, and **11.7 kWh/K** for the effective capacity. Adding ventilation back for the outage gives \(69.1 + 6.5 = 75.6\) **W/K** for the whole house. This is an in-use coefficient, not a U-value for the walls. The [SMETER methodology](https://assets.publishing.service.gov.uk/media/677d4b4699c93b7286a39767/smeter-validation-methodology.pdf) explains why that distinction matters in occupied homes.

The house released an estimated \(11.73\times1.425\approx16.7\) kWh from storage. Now the original question has an answer:

$$
\begin{aligned}
&\underbrace{18.53}_{\rm appliances}+\underbrace{4.69}_{\rm people}+\underbrace{3.30}_{\rm sun}\\
&+\underbrace{16.71}_{\rm storage}\approx43.2\ \rm kWh.
\end{aligned}
$$

That's **1.38 kW of average heat loss**. In the central estimate, the appliances supplied slightly more heat than the building released. The low appliance estimate reverses that order.

As a thought experiment, I replayed the electrical loads with the fitted capacity and loss coefficient. Heat supplied early counts less at restart because some has already escaped. For each interval I discounted the heat by the exponential decay with time constant \(1000C/H_{\rm total}\). Without those electrical gains, with everything else unchanged, the model puts the house **another 1.1–1.7 °C colder** at restart. That is a model comparison, not a second observation.

### How much should we trust 75.6?

Two equations fit two parameters exactly. Agreement on those two periods is automatic. The interesting column is the third one. With more than seven hours of recorded openings, the model predicted **81.62 kWh** of losses. The balance of inputs and storage change gave **81.03 kWh**, a difference of 0.74%. That period implies 77.5 W/K including ventilation. Both calculations share assumptions and sensors. The small difference is not a claim of 1% accuracy.

![Twenty-seven fits. Estimated heat loss rises with assumed occupant numbers, solar gain and the fraction of appliance electricity that warms the rooms. Results span 60 to 91 W/K.](/img/posts/sendom-heat-pump-outage/scenarios.png)

I refitted both parameters for three appliance cases, one to three adult equivalents and half, all or 1.5 times the modelled solar gain. The 27 combinations gave **60–91 W/K** and **9.9–13.5 kWh/K**. That's a sensitivity range, not a confidence interval. It doesn't cover every source of error, especially airflow, sensor placement and the assumption that one temperature represents the whole building.

[Download the three anonymised energy balances (CSV)](/img/posts/sendom-heat-pump-outage/balances.csv). The central fit needs only base R:

```r
b <- read.csv("balances.csv")
D <- b$degree_hours
V <- b$vent_kwh + b$opening_kwh
people <- 2 * 75 * b$hours / 1000
appliances <- (b$electric_low + b$electric_high) / 2
G <- b$heating_kwh + b$solar_kwh + people + appliances
fit <- b$period != "Holdout"
X <- cbind(W_per_K = D / 1000, kWh_per_K = b$change_k)
p <- solve(X[fit, ], (G - V)[fit])
print(p)
data.frame(period = b$period,
           total_W_per_K = 1000 * (G - p[2] * b$change_k) / D,
           predicted_kWh = p[1] * D / 1000 + V,
           balance_kWh = G - p[2] * b$change_k)
```

## What the result means for a house this size

The earlier six-zone model gave about 46 W/K and 18 kWh/K. A separate single-zone calculation used 57.3 W/K and 8.35 kWh/K. Their time constants were about 391 and 146 hours respectively. The new fit gives **155 hours**, or 6½ days. That is the time to lose about 63% of the original indoor–outdoor temperature difference with no gains and constant weather, not the time the house stays comfortable.

The new fit uses the old zone weights and ventilation assumptions, but it doesn't fix the old total capacity or heat loss. Its short winter window, appliance estimates and use of room air as a proxy for stored heat all affect the result. The house didn't suddenly get worse. The disagreement is a reason to test more cold spells.

At 22 °C indoors and an illustrative −18 °C outside, the temperature difference is 40 K. Multiplying by the fitted coefficient gives **3.02 kW** before internal or solar gains, with 2.40–3.64 kW across the scenarios. This extrapolates well beyond the weather during the stop.

| Area used as the denominator | Loss per m² per K | At a 40 K difference |
|---|---:|---:|
| 140 m² along the floors | 0.54 W/(m²·K) | 21.6 W/m² |
| About 110 m² of usable floor area | 0.69 W/(m²·K) | 27.5 W/m² |

For scale, the [EU30 design guide, section 1.4.4](https://instytuttrendow.pl/wp-content/uploads/2026/02/Podrecznik-dobrych-praktyk-EU30.pdf) gives about 25–30 W/m² of heated area. The [Passive House Institute](https://passipedia.org/basics/building_physics_-_basics/heating_load) discusses a 10 W/m² heating load. Neither is a direct comparison with an extrapolated gross loss from an occupied house. The area definitions, weather and treatment of gains differ. This is not a design load calculation or an energy certificate.

## Conclusions

* **The house cooled slowly in mild winter weather.** The living room and two bedrooms lost 1.0–1.1 °C by the restart. The other rooms did not all behave that way. A single reading after 24 hours would have missed most of the story.
* **The meter changed the explanation.** Electrical loads plausibly supplied 14.6–22.5 kWh of heat during the stop. Ignoring them would make the insulation look better than the evidence supports. Around 76 W/K including ventilation is a useful working estimate for this house, not a rating for every Sendom building.
* **The return thermometer recovered in minutes.** We know how much water passed the flow meter, but not how much of it had already been round once. A floor sensor would tell us much more about how much heat the screed still needed. The event alone doesn't justify changing the −1 °C curve offset.
* **The most useful alarm would have come after the voltage recovered.** Check that the heat pump is enabled and circulation has resumed when heating is expected. In this case the outdoor reading looked normal again in a minute. The water stayed still for another 30 hours.
