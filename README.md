<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="./assets/header-mobile-still.webp">
  <source media="(max-width: 600px)" srcset="./assets/header-mobile.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/header-still.webp">
  <img src="./assets/header.webp" width="100%" alt="AI does the work. You decide what gets through. OrPaynter, Inc.">
</picture>

I'm Oliver Paynter. I went from roofing to building AI that has to ask before it acts.

<img src="https://komarev.com/ghpvc/?username=orpaynter&base=1000&label=visits%2C+counting+from+1%2C000&color=07152b&style=flat-square" alt="Visit counter, counting up from 1,000">

## The $40,000 boat

You tell your AI to send $40,000 for a boat.

It sends $400,000.

One extra zero, and no way to get it back. The AI wasn't stupid. It was fast, sure of itself, and wrong, and nobody was standing between it and the money.

I'm building what stands there.

## Go ahead, add the zero

Here's [an order someone already approved](./boat/order.txt). This is its fingerprint:

```
67ce9f1cb43e017d91d9420d604ab07b6cad8989670482a7e5af4713cd899725
```

Check it yourself in a Mac or Linux terminal. You should get the same one.

```sh
curl -s https://raw.githubusercontent.com/orpaynter/me/main/boat/order.txt | shasum -a 256
```

Now be the AI, and slip in the extra zero.

```sh
curl -s https://raw.githubusercontent.com/orpaynter/me/main/boat/order.txt \
  | sed 's/40,000/400,000/' | shasum -a 256
```

The fingerprint changes. What got approved is no longer what's about to be sent, so it should never go out.

The order is made up, and this is the smallest piece of the idea. The rest isn't on this page.

## What I'll tell you

- It's called ORP-Hive. AI does the work, and a named person approves anything that can't be undone.
- It can get better at the job. It can't give itself more authority.
- Roofing is where it started, not where it stops.
- It has passed its tests on made-up data, not on a customer's job. It isn't for sale yet, and nobody has paid for it.

<details>
<summary><b>What I won't tell you yet</b></summary>

<br>

Most of my repositories are private, and that's on purpose.

If you have a guess about what's in them, [send it to me](mailto:Ov@orpaynter.com?subject=My%20guess). I'll tell you if you're close.

</details>

## Find me

[orpaynter.ai](https://orpaynter.ai)<br>
[Ov@orpaynter.com](mailto:Ov@orpaynter.com)<br>
[OrPaynter, Inc. on GitHub](https://github.com/Orpaynter-Inc)

<sub>OrPaynter, Inc. Patent pending. The counter was set to start at 1,000 and goes up each time this page loads.</sub>
