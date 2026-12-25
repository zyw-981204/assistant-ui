# @assistant-ui/variants

## 0.0.8

### Patch Changes

- [#11720](https://github.com/assistant-ui/assistant-ui/pull/11720) [`33af6a8`](https://github.com/assistant-ui/assistant-ui/commit/33af6a8b459650db18c721b9f2036b8733f9d764) - recognize groups after escaped backticks in MDX and keep notes out of inline code examples. ([@jimmyallinai](https://github.com/jimmyallinai))

- [#11707](https://github.com/assistant-ui/assistant-ui/pull/11707) [`7706e0c`](https://github.com/assistant-ui/assistant-ui/commit/7706e0c465d6c845ac8bce7935fdddf3c0c7e957) - keep sample tags inside MDX code fences out of variant scans and note edits. ([@jimmyallinai](https://github.com/jimmyallinai))

- [#11712](https://github.com/assistant-ui/assistant-ui/pull/11712) [`ad60aae`](https://github.com/assistant-ui/assistant-ui/commit/ad60aae7ab0a1715490ab74eed301b18c0c07d5b) - attribute notes to their enclosing variant or group and prevent conflicting note IDs from overwriting or deleting another marker. ([@jimmyallinai](https://github.com/jimmyallinai))

## 0.0.7

### Patch Changes

- [#11537](https://github.com/assistant-ui/assistant-ui/pull/11537) [`decb51b`](https://github.com/assistant-ui/assistant-ui/commit/decb51bb39347058d45a09f132ef2d67e15c3546) - fix: keep the published React and Next.js handler declarations usable with TypeScript 7.1 and update the bundled starter to the same compiler. ([@Yonom](https://github.com/Yonom))

## 0.0.6

### Patch Changes

- [#11248](https://github.com/assistant-ui/assistant-ui/pull/11248) [`9649a52`](https://github.com/assistant-ui/assistant-ui/commit/9649a524f1bebca5d0b69717764674c3924bfe1d) - Treat `box-shadow: currentcolor none` as an unpainted box in `measureNodes`, matching CSS Borders 4 longhand serialization. ([@okisdev](https://github.com/okisdev))

## 0.0.5

### Patch Changes

- [#10604](https://github.com/assistant-ui/assistant-ui/pull/10604) [`9c7de04`](https://github.com/assistant-ui/assistant-ui/commit/9c7de0413212819811d38af4a30944e9611859d1) - fix: the Next.js route handlers now check the client address like the Vite plugin, and refuse requests whose address is unknown unless `allowRemoteClients` is set. ([@Yonom](https://github.com/Yonom))

## 0.0.4

### Patch Changes

- [#10062](https://github.com/assistant-ui/assistant-ui/pull/10062) [`6d3af49`](https://github.com/assistant-ui/assistant-ui/commit/6d3af4965f10f6f1b89924826370ca0ad00d455f) - fix: refuse non-loopback vite clients unless `allowRemoteClients` is set. ([@okisdev](https://github.com/okisdev))

## 0.0.3

### Patch Changes

- [#9261](https://github.com/assistant-ui/assistant-ui/pull/9261) [`f135c35`](https://github.com/assistant-ui/assistant-ui/commit/f135c351f1f34e87cafcf20338e7f63e4182a010) - Ship the `/variants` agent skill at `skills/variants/SKILL.md`, so it always matches the installed version. ([@Yonom](https://github.com/Yonom))

## 0.0.2

### Patch Changes

- [#9255](https://github.com/assistant-ui/assistant-ui/pull/9255) [`782efe0`](https://github.com/assistant-ui/assistant-ui/commit/782efe09731594b0e40b6837f3ba95a49d3cf06e) - Keep outlines on regions that move, let the sidebar resize and animate open and closed, toggle the canvas from its button, show the shortcut with Mac symbols on Apple platforms, and tint the switcher warm. ([@Yonom](https://github.com/Yonom))

## 0.0.1

### Patch Changes

- [#9254](https://github.com/assistant-ui/assistant-ui/pull/9254) [`476c655`](https://github.com/assistant-ui/assistant-ui/commit/476c655fb49841d61f587c8c369e66bafe2894e9) - Publish `@assistant-ui/variants` to npm. ([@Yonom](https://github.com/Yonom))
