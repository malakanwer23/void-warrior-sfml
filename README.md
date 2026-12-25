# Void Warrior

Our team placed **fifth** in the [Structured Programming Competition](https://www.linkedin.com/feed/update/urn:li:activity:7369403256864673793/) at Ain Shams University with this three-stage shooter built in **C++ and SFML**.

<p align="center"><a href="https://www.linkedin.com/feed/update/urn:li:ugcPost:7366846181554933765/"><img src="assets/gameplay.gif" alt="Seven stills from the team video, from the main menu through all three stages" width="550"></a></p>

[Watch the full recording](https://www.linkedin.com/feed/update/urn:li:ugcPost:7366846181554933765/) · [Open the menu screenshot](assets/menu.jpg) · [Playtest guide](docs/review.md)

## What changes between stages?

![Gameplay frames from the original team video. Stage one limits ammunition, stage two introduces shields and unlimited ammunition, and stage three adds a weapon upgrade and increasing difficulty.](assets/three-stages.svg)

## Try a playtest

<details>
<summary>How would you check that stage two really has unlimited ammo?</summary>

Fire continuously without collecting ammunition. Compare the counter and projectile behavior with stage one. A counter that says “Infinite” is only part of the test. The player must still be able to fire after the first stage’s supply would have run out.

</details>

<details>
<summary>How would you test the survival weapon upgrade?</summary>

Start a new run and confirm the pistol is equipped. Track vampire defeats until the assault rifle becomes available. Restart and check whether the initial weapon resets. The exact unlock threshold is undocumented.

</details>

The 14-second preview is a sequence of stills from the team recording. The [project archive](https://www.linkedin.com/in/malak-anwer/details/projects/) contains no playable build or C++ source. The scenarios above are suggested tests.

---

[Malak Anwer](https://github.com/malakanwer23) · [Selected projects](https://github.com/malakanwer23/learning-and-credentials#selected-projects)
