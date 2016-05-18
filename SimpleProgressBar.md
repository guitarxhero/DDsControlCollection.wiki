Goal: A mostly-compatible `ProgressBar` with some WPF properties and extra features.

![dd](https://guitarxhero.github.com/DDsControlCollection/SimpleProgressBar.png)

So far:
- ForeColor and BackColor support.
- Padding support via `Padding`.
- Border property via `BorderThickness` and `BorderColor`.
- Vertical and horizontal orientations via `BarOrientation`.
  - Inversion is possible via `InvertOrientation` (`RightToLeft` also applies).
- Text via `Text`.
  - Custom font and size.
  - Text color via `TextColor`.
  - Text styles via `TextStyle`.
    - `ProgressBarTextStyle.None` - Hidden
    - `ProgressBarTextStyle.ValueOnMaximum` - Value / Maximum
    - `ProgressBarTextStyle.Pourcentage` - Number%
    - `ProgressBarTextStyle.UserDefined` - Manually defined
- Style support via `Style`.
  - Continuous. (Default)
  - Marquee.
    - Marquee animation via `MarqueeAnimation`.
      - `MarqueeAnimation.Slide` - Sliding animation like the one found in Windows. (Default)
      - `MarqueeAnimation.Bouncy` - Block bouncing back and forth.