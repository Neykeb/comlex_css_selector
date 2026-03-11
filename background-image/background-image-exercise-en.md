## Exercise — Background Properties

**Goal:** Practice the various `background-*` properties.

**Instructions:**

Find a free-to-use image online (e.g., from [unsplash.com](https://unsplash.com) or [picsum.photos](https://picsum.photos)) and use it as a background on a tall `<section>` element (at least `height: 100vh`).

```
# Urls I used:
"https://picsum.photos/seed/coffee/1600/900"
"https://picsum.photos/seed/nature/1600/900"
```

Apply these requirements one by one, observing the effect of each change before moving to the next:

1. Set the image with `background-image`.
2. Stop it from repeating with `background-repeat: no-repeat`.
3. Make it cover the entire section with `background-size: cover`.
4. Center it with `background-position: center`.
5. Now set `background-attachment: fixed` — scroll the page and observe the parallax effect.
6. Add a semi-transparent dark overlay using `background-color: rgba(0, 0, 0, 0.4)` — but wait, you can only set one `background` per element... how do you solve this? (Hint: research `multiple backgrounds` in CSS.)

7. Repeat the same background properties on another section, in order to be able to scroll between two sections with the same background image and see the parallax effect more clearly.

- Use the following site as a reference: [Background Parallex Effect](https://ndimoforaretas.github.io/background-image/index.html)

**Bonus:** Rewrite all your background properties as a single `background` shorthand line.
