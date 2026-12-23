# Ferrocell Lab

[简体中文](./README.md) · **English**

Move a magnet under a virtual glass plate and watch the golden arcs shift. Add a second magnet, hold both in place, then reverse one of them. Watch the pattern between the two magnets separate and reconnect.

![Two matching discs in the simulator, with magnets on the left and settings on the right](./docs/images/lab.png)

*Select a magnet on the left, drag its number on the plate to move it, and adjust the lighting and orientation on the right. The five icons below the plate change the selected magnet’s shape.*

## Open the simulator

Download [ferrocell-lab.html](./ferrocell-lab.html) and open the saved file in a modern browser such as Chrome or Edge. Everything runs offline in that one file.

The interface is in Chinese. The instructions below include the on-screen labels. On a phone, tap **磁铁** to select magnets and presets, or **调节** to adjust the lighting and the selected magnet. Scroll inside the panel to reach the rotation controls.

**Quick demo.** Select **同向双磁铁** (two magnets with matching polarity). Watch the gap between the two dark centers as you press `V` a few times. Press `H` to hide or restore the controls.

## Four experiments

### 1. Trace a single light

Click **重置** (reset) and press `Space` to pin the disc. Set **环形灯珠** (LED count) to 1. Find the light at the rim and follow the nearly closed arc it produces. Try 3, 8, 15 and 48 LEDs. Look for bright points where the arcs cross.

![A single disc illuminated by 1, 3, 15 and 48 LEDs](./docs/images/leds.png)

*Only the LED count changes. Follow the arc from one LED, then find the crossings produced by three. At 48 LEDs the arcs crowd together into a bright ring near the center.*

### 2. Bring two magnets together

1. Reset the scene. Move the pointer to the left half of the plate and press `Space` to pin the first disc.
2. Press `A` to add a second disc. Move the pointer to the right half and slowly approach the first disc.
3. When the arcs meet, press `Space` to pin the second disc. Press `V` to reverse its polarity. Compare the bright arcs and dark gap between the discs.
4. Use the eye icon beside the second magnet to hide and show its contribution while the first magnet stays in place.

![One disc, two discs with matching polarity, then two with opposite polarity](./docs/images/polarity.png)

*From left to right, the first disc acts alone, a second disc joins it with matching polarity, then the second disc reverses. The connected dark centers separate and nearly vertical arcs fill the gap. The arrows indicate polarity.*

**Try complete cancellation.** Click **重置** and leave the pointer over the reset button. Press `A`, `Space`, `Home`, then `V`. The two identical discs now occupy the same position with opposite magnetic moments. Only the illuminated glass remains. Press `V` again to bring the pattern back. This idealized test works because the simulator allows magnets to overlap.

### 3. Break the symmetry

Choose **四角交替** (four magnets with alternating polarity). Look for a cross at the center. Drag one numbered marker and watch the crossing shift. Press `2` to turn the selected disc into a bar magnet. Drag with the left mouse button to tilt it, then use the wheel to vary its distance from the glass.

Presets replace the current arrangement. Use **添加磁铁** or `A` to keep the existing magnets and add another, up to eight in total.

![Four alternating discs, the upper-left disc moved outward, then replaced by a tilted bar](./docs/images/symmetry.png)

*Move the upper-left disc outward, then replace it with a bar set to 28° yaw and −33° roll. The other three magnets stay fixed. Track the central crossing and the arcs in the upper-left corner.*

### 4. Separate the glass glow from the magnetic pattern

Pin the magnet and keep the LED count constant. Change one setting at a time.

| Setting | What to look for |
| --- | --- |
| Set **磁流体浓度** (relative concentration) to 0× | The arcs disappear, leaving the illuminated glass and LEDs. |
| Raise concentration from 1× to 3× | The bands broaden, fine lines lose contrast and less background light comes through. |
| Restore 1× and set **玻璃底光** (glass illumination) to 0% | The magnetic pattern remains against black. |
| Raise glass illumination to 100% | The rim and the inward glow around each LED become more visible. |

![Relative concentrations of 0×, 1× and 3× with glass illumination at 38%](./docs/images/density.png)

*Glass illumination stays at 38%. The bare plate is visible at 0×. At 1× you can trace individual arcs. At 3× the bands broaden and the crossings are harder to distinguish.*

![Glass illumination at 0%, 38% and 100% with concentration fixed at 1×](./docs/images/glass.png)

*Concentration stays at 1×. Compare the rim across the three images. The central pattern remains visible even when the glass illumination is set to 0%.*

## Controls

| Input | Action |
| --- | --- |
| Move pointer / `Space` | Position the active magnet / toggle pinning |
| Middle-drag / drag a numbered marker | Move the active magnet / move a specific magnet |
| Left-drag / right-drag | Yaw and pitch / roll |
| Hold `X`, `Y` or `Z` and left-drag | Rotate around one axis. Hold `Shift` for fine adjustments. |
| Wheel / click an axis tip | Adjust distance from the glass / align orientation |
| `1`–`5` | Disc, bar, ring, horseshoe, four-pole array |
| `A` / `V` | Pin existing magnets and add one / reverse the selected magnet |
| `R` / `Home` | Reset orientation, distance and strength / center the selected magnet |
| `H` / `F` / `?` | Toggle controls / toggle fullscreen / open help |
| Tap / one-finger drag / two-finger twist or pinch | Position / rotate / roll or adjust distance |

Turn off **滚转时联动环灯** to keep the lights stationary while rolling the magnet. A face-on disc is rotationally symmetric. Try a bar magnet to see the effect more clearly.

## How the model works

Each magnet is represented by a set of magnetic dipoles. At each point on the plate, the simulator adds their field vectors, estimates how particle chains align with the resulting field, then calculates the light scattered toward the viewer from each LED.

The arcs show an optical response. They cannot be read as individual field lines or calibrated field-strength measurements. Concentration, distance and magnetic strength use relative units. Magnets stay where you put them, with no simulated attraction, repulsion or collisions.

For the optics of a physical ferrocell, see Optica’s [Horocycles of Light in a Ferrocell](https://www.optica-opn.org/home/articles/volume_32/december_2021/extras/horocycles_of_light_in_a_ferrocell/).
