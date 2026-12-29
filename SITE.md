# CaitFit website

Preview website for Caitlin Rowe (CaitFit), built from the Halfpenny Digital personal trainer template.

## Build and edit

All site copy, colours and image choices are in `content.json`. The original research pack is in `BRIEF.md`, `photos/` and `videos/`.

```bash
npm install
npm run build
npm start
```

The build writes the deployable site to `public/`. Vercel builds from the repository root using `vercel.json`. The enquiry form is a client-side preview and does not send messages.

## Photo pack naming

Use about 25 strong, real photos. Prefer portrait orientation.

| File | Use |
| --- | --- |
| `photos/hero-01.jpg` | Main hero. Portrait, solo. |
| `photos/hero-02…`, `hero-03…`, `hero-04…` | Optional additional photos from the same shoot. |
| `photos/owner-NN-*.jpg` | Portraits and selfies. `owner-01` should ideally be a strong portrait with the face visible, for the story. |
| `photos/action-NN-*.jpg` | Running, outdoor and moving shots. |
| `photos/training-NN-*.jpg` | Gym sessions, equipment and POV shots. |
| `photos/extras/` | Weak shots. Never selected automatically, but can be referenced manually. |

Examples: `hero-01.jpg`, `hero-02-outdoor.jpg`, `owner-01-portrait.jpg`. JPG, JPEG, PNG, WebP, AVIF and TIFF are supported. The description after the number is optional. Files are sorted numerically. Unrecognised filenames are ignored by auto mapping and reported during the build.

Put optional clips in `videos/`. MP4 is preferred; MOV, M4V and WebM are also accepted.

## Automatic image mapping

Set this in `content.json`:

```json
"images": "auto"
```

Slots are filled in this order, each taking the lowest-numbered unused photo from the preferred categories:

| Slot | Preferred category, then fallbacks |
| --- | --- |
| `hero` | `hero` → `owner` → `action` → `training` (normally `hero-01`) |
| `storyPortrait` | `owner` → `action` → `training` → `hero` (normally `owner-01`) |
| `services.inPerson` | `training` → `action` → `owner` |
| `online` | `action` → `owner` → `training` |
| `services.online` | `owner` → `training` → `action` |
| `services.hybrid` | `action` → `training` → `owner` |
| `storySecond` | Remaining `owner` → `action` → `training`; hidden if none remain |
| `gallery` | Up to 10: remaining hero photos (`hero-02`, `hero-03`, …), then cycling through `action`, `owner`, `training` |
| `results` | Up to 4, cycling through remaining `training`, `action`, `owner` |
| `videoPoster` | A frame from the video; if ffmpeg is missing, the hero photo |

All remaining `hero` photos are reserved for the start of the gallery. The gallery is filled before the results, while reserving up to four unused non-hero photos (or half of them, if fewer) for results. If a small pack runs out of distinct photos, the main slots may reuse a photo. `photos/extras/` is never used automatically. Automatic alt text is generic and based on the trainer's name and photo category.

Preview the automatic selection without building:

```bash
npm run map
```

### Manual mapping and overrides

The default `content.json` maps every slot explicitly to reproduce Sof's site. A slot can be:

- a filename relative to `photos/`, such as `"hero-01.jpg"`;
- an object with optional alt text and cropping:

  ```json
  { "file": "owner-01-portrait.jpg", "alt": "Alex smiling outdoors", "position": "center 20%" }
  ```

- `"auto"` to use that slot's automatic choice;
- `null` (or `[]` for a list) to hide it.

`images.gallery` and `images.results` are lists. Result images can also have a `"label"`. Photos in extras can be used manually, for example `"extras/extra-photo.jpg"`.

To use automatic mapping with a few overrides:

```json
"images": {
  "auto": true,
  "storySecond": null,
  "videoPoster": { "file": "training-01-squat.jpg", "alt": "Training in the gym" }
}
```

## Content reference

All site copy is in `content.json`.

| Field | Purpose |
| --- | --- |
| `tradingName`, `firstName`, `fullName` | Trainer and business identity |
| `wordmark.first`, `wordmark.middle`, `wordmark.last` | Three wordmark parts, e.g. `Coached` / `by` / `Sof`. Any part can be `null`. |
| `instagram` | `handle` and `url`; URL can be `null` to derive it from the handle. Set the whole object to `null` to hide Instagram links. |
| `location` | `area` and `region` |
| `faviconInitials` | Favicon letters; `null` derives them from the wordmark |
| `colours` | Hex values: `accent`, `accentLight`, `dark`, `offWhite` |
| `meta` | `title`, `description`, `url`, and optional Open Graph and Twitter titles and descriptions |
| `hero` | `eyebrow`, `headline`, `subline`, `primaryCta`, `secondaryCta` |
| `story` | Heading, `paragraphs`, `credentials` chips, `specialisms` chips |
| `train` | Heading, intro, `points`, and `video` |
| `services.items` | `inPerson`, `online`, `hybrid`; each has intro-strip copy, card copy, optional tag, call to action and form option |
| `online` | Heading, intro, `benefits` (what you get), `steps`, `audience` (who it's for) |
| `gallery`, `results` | Section headings and copy; images are under `images` |
| `kit` | Optional kit/affiliate line: `title`, `text`, `url`, `linkLabel`. Set `kit` to `null` to hide it. Without a custom URL, the link goes to Instagram. |
| `faq.items` | List of `question` and `answer` |
| `contact` | Enquiry section and preview-form copy |
| `navigation`, `mobileCta` | Fixed header, overlay menu and bottom mobile buttons |
| `images` | `hero`, `storyPortrait`, `storySecond`, `services.inPerson`, `services.online`, `services.hybrid`, `online`, `gallery`, `results`, `videoPoster` |

Headlines use `{ "text": "Plain text", "accent": "italic accent." }`. The accent can be `null`.

Any text value can contain these tokens, which are replaced at build time:

`[[firstName]]`, `[[fullName]]`, `[[tradingName]]`, `[[area]]`, `[[region]]`, `[[location]]`, `[[locationDisplay]]`, `[[instagram]]`, `[[instagramUrl]]`.

Setting a section to `null` or emptying the list it depends on hides that section, along with navigation links to it.

### Video

```json
"video": { "file": "auto", "alt": "[[firstName]] training", "posterTime": 0 }
```

- `file`: a filename in `videos/`, or `"auto"` for the first video. Set `train.video` to `null` to disable the video.
- `posterTime`: seconds into the video for an extracted poster. Sof's original poster is at 8 seconds.
- `images.videoPoster`: a mapped photo takes priority over extracting a video frame. Use `null` or `"auto"` to extract a frame. If there is no video but a poster photo is mapped, the photo is shown.

If ffmpeg is installed, the build compresses the video to a muted H.264 MP4. If it is missing, the build prints a warning and copies the original video unchanged. Vercel's build environment may not include ffmpeg; in that case the original video is deployed, so use a reasonably small MP4.

## Files

- `content.json` — all client content, colours and image mapping
- `examples/new-client-content.json` — generic starting content for a new client
- `src/index.template.html` — page template
- `src/styles.css`, `src/main.js`, `src/fonts/` — styles, interactions and self-hosted fonts
- `scripts/build.mjs` — renders HTML and generates responsive WebP images, video, poster, Open Graph image, favicon and Apple touch icon
- `public/` — generated output; do not edit

Keep the fixed top navigation and fixed mobile bottom bar.
