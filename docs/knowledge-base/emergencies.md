---
description: "Emergencies in BeyondATC: declaring a Mayday or Pan Pan, diversions, emergency descents, priority on arrival, minimum fuel, squawk 7700 and radio failure."
og_description: "Emergencies in BeyondATC: declaring a Mayday or Pan Pan, diversions, emergency descents, priority on arrival, minimum fuel, squawk 7700 and radio failure."
---

# Emergencies

You can declare various emergencies in BeyondATC which allow you to divert and get priority handling from ATC. This page explains what emergencies are handled, how the interaction will work and how BATC will react to your emergency.

!!! info "When is the Emergency menu available?"
    The **Emergency** menu is available once you are airborne and talking to Tower or a radar controller (Departure, Approach or Center). If flying VFR flights you can also declare emergencies with FIS, AFIS, Air/Ground and Flight Service units. Ground emergencies are not supported.

---

## Declaring an emergency

Open **Emergency**, choose **Mayday** or **Pan Pan**, then pick the nature of your emergency.

| Call | Use it when | ATC handling |
|---|---|---|
| **Mayday** | You are in distress and need immediate assistance | Full priority. You will be treated as *"emergency traffic"* |
| **Pan Pan** | You have an urgent problem, but no immediate danger | Priority closer to the airport. You will be treated as *"priority traffic"* |

You can choose from the following: **Engine failure**, **Fire or smoke**, **Pressurisation**, **Low fuel**, **Flight controls**, **Electrical**, **Landing gear**, **Medical**, **Bird strike** or **General problem**.

You can of course declare by voice, for example *"Mayday, mayday, mayday, Swiss 3PH, engine failure"*. If you declare Mayday or Pan Pan without a reason, ATC will ask you for the nature of your emergency.

!!! tip "Changing your mind"
    Once you have declared an incident, you will be able to **Upgrade to Mayday**, **Downgrade to Pan Pan** or, if resolved, **Cancel Emergency**.

---

## What ATC will ask you

ATC will ask you some questions to establish the nature of the emergency and your intentions.

| Speaker | Response |
|---|---|
| :material-airplane: SWR3PH | Mayday, mayday, mayday, Swiss 3PH, engine failure. |
| :simple-tower: Munich Radar | Swiss 3PH, roger Mayday, say intentions. |
| :material-airplane: SWR3PH | Swiss 3PH, request return to Zurich. |

| ATC asks | When | You answer |
|---|---|---|
| *"Say nature of emergency"* | You declared without saying what is wrong | Pick the problem from the list or advise of a 'general problem' |
| *"Do you require descent?"* | A pressurisation problem above 10,000 feet | **Affirm, Descent** or **Negative, No Descent** |
| *"Say intentions"* | Always, once ATC knows the problem | See [Your intentions](#your-intentions) |
| *"When able, say souls on board"* | Once your intentions are known | **Report Souls on Board**. |

---

## Your intentions

After *"say intentions"* you will see the following options:

| Button | What happens |
|---|---|
| **Fly Back to (departure)** | ATC will vector you back to your departure airport |
| **Divert to (alternate)** | You are cleared to an alternate from your SimBrief flight plan |
| **Divert to (airport)** | The three nearest suitable airports are offered. ATC will vector you to the one you choose. ETOPS airports from your flight plan are also listed, marked **(ETOPS)** |
| **Continue to (destination)** | You carry on to your destination with priority |
| **Stand By** | Use this if you need more time to decide what to do |

You can also answer by voice with the airport's name or ICAO code, *"return to the field"* or *"the nearest airport"*.

If you need to change your plan later, use **Emergency > Change Intentions**.

---

## Immediate returns

If something goes wrong just after takeoff, you can return to your departure airport straight away. Declare a Mayday or Pan Pan, and when ATC asks for your intentions use **Fly Back to (departure)** or say *"request return to the field"*.

- If you are still with Tower, you will be told to expect vectors. The next radar controller will then give you your first heading without you needing to ask again.
- If you are already with a radar controller, you will be given a heading, a level and the approach to expect straight away.
- ATC will not climb you any further. If you are still climbing, you will be levelled off at the next safe level.
- You will be given the runway you departed from if it is still in use for arrivals. If you need a different one, use **Emergency > Change Runway**.

From there you will be vectored to the approach as a priority arrival (see [Priority on arrival](#priority-on-arrival)).

---

## Diverting to your alternate

It is important to note that you do not need to declare an emergency to divert. When you are airborne with a radar controller, open the **Emergency** menu and choose **Divert to (alternate)**, or just say *"request diversion"*. BeyondATC loads every alternate from your SimBrief flight plan (SimBrief currently supports up to 4 alternates + ETOPS fields).

ATC will clear you to the alternate with a direct to the first fix of the alternate route and a new level. From there the flight continues as a normal arrival.

---

## Emergency descent

When you are above 10,000 feet and need to descend immediately use **Emergency > Emergency Descent**. Note, doing this will declare a Mayday for you.

ATC will clear you down to 10,000 feet (or to the lowest safe level above terrain if that is higher). By voice you can also ask for a level of your own, for example *"emergency descent to 8,000"*.

---

## Priority on arrival

After declaring an incident, as you get close to the airport, BATC will make more room for you to ensure there are no issues on landing. For example when close to the airport:

- Departures are held short of your runway, and crossings are stopped.
- Arriving traffic will be put into holds or sent around.
- You will not be given any speed control.

When you reach Approach and under Mayday, you'll be asked which runway you want: *"Swiss 3PH, you are number one, can you accept runway 26L?"*. You can accept, or ask for any other runway at the airport.

With a Pan Pan you will need to ask if you need priority approach with **Emergency > Priority Approach**. VFR flights with Tower should use **Emergency > Priority Landing Runway (runway)** instead, for both Mayday and Pan Pan.

After that, **Emergency > Change Runway** lets you pick another runway while you are with Approach.

!!! info "Note"
    Once you have landed and vacated the runway, ATC will release the held traffic and normal airport operations will resume.

---

## Minimum fuel

If you are in a situation where your fuel state is becoming an issue, you can advise ATC that you are at minimum fuel. **Emergency > Minimum Fuel** will tell ATC you cannot accept any delay. Note this is not an emergency and you will not get priority over other traffic, but ATC will not slow you down for spacing, and will not refuse a shortcut because of other arrivals.

If your fuel state gets worse, declare a Pan Pan or Mayday with **Low fuel**.

---

## Squawk 7700

If you set 7700 without making any radio call, ATC will ask you to confirm you are declaring an emergency. You can answer **Affirm, Mayday**, **Affirm, Pan Pan** or **Negative**.

If you do not answer, ATC will treat it as a legitimate Mayday call.

---

## Radio failure

If you set squawk **7600**, ATC will handle you as an aircraft with a radio failure. You will get the same priority at the airport as a Mayday.

1. ATC will call you and ask you to *"squawk ident"* if you can hear them.
2. Press IDENT on your transponder, or use the **Ident** button in BeyondATC.
3. If ATC sees your ident, they will continue to pass you instructions. You do not need to read anything back.
4. If ATC does not see an ident, they will assume you are flying your flight plan and give you the wind and runway at your destination.

When your radio is working again, change your squawk back, use the **Radio Working** button or just make a call. ATC will let you know they are reading you.

---

## Rejected takeoffs

If you need to reject your takeoff while rolling, use **Reject Takeoff** or just say *"rejecting takeoff"*. You do not need to declare an emergency.

1. Tower will acknowledge and ask you to advise when you are clear of the runway. The runway stays blocked for other traffic until you do.
2. Once you have vacated, use **Report Clear of Runway**.
3. On Ground you can then choose **Request Taxi Back to Runway** for another attempt, or **Request Taxi to Parking** to return to the gate. VFR flights get the usual VFR ground options instead.

!!! info "Note"
    At airports without a Ground frequency, Tower will handle your taxi request instead.

---

## Uncontrolled fields

On a CTAF or UNICOM frequency there is no controller to help you. The **Emergency** menu will broadcast your Mayday or Pan Pan to other traffic instead, and no one will reply.

---

## See also

- [IFR Cruise](../ifr/cruise.md)
- [IFR Arrival](../ifr/arrival.md)
- [Uncontrolled Fields & Aerodrome Services](../vfr/uncontrolled-fields.md)
