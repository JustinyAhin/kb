# AI pictures with Codex

Use this runbook when an agent makes the pictures of a content site with the Codex CLI.
Checked: 2026-12-03 against Codex CLI 0.173.0. The run data is from one run with 0.172.0.
For where the files go, see [Statamic as a headless CMS](../stacks/statamic/headless-cms.md).

## When AI pictures are acceptable

| Use                                                                    | AI pictures                                   |
| ---------------------------------------------------------------------- | --------------------------------------------- |
| Diagrams, charts, stencils, coloring pages, patterns                   | Acceptable, with a label and a check          |
| A picture that the reader shows to a professional who must copy it     | Use them only as a labelled start. Replace them with real photos on the pages that get traffic |

A wrong picture is worse than no picture. Each picture must pass the reject rule before it is committed.

## 1. Check the tool

```sh
codex --version
codex features list | grep image_generation
```

The `image_generation` feature must show `true`. It is stable and on by default in 0.173.0. Make 3 test pictures first and look at them.
If Codex makes no picture, or the test pictures are wrong, stop. Do not use a different picture source without a decision.

## 2. Run Codex

Run it in an empty scratch folder, not in the repository:

```sh
codex exec --skip-git-repo-check -s workspace-write "$(cat prompt.txt)" < /dev/null
```

- `< /dev/null` is necessary when the command runs in the background. Without it, Codex reads an empty stdin, asks "What would you like me to work on?" and makes nothing.
- Up to 3 runs in parallel worked, each in its own folder. Matched pairs ran 4 in parallel.
- Time in the run: about 40 seconds for each picture. 3 parallel runs made 27 pictures in about 6 minutes.
- Output in the run: a 1254 × 1254 PNG of about 2.5 MB for each picture.

## 3. Prompt for one picture of each subject

One prompt can ask for many pictures. Give the shared rules one time, then one line for each subject.

```text
Use your image generation tool to make one square image for each <subject type> below.
Each image: a clean, realistic studio photo of <what is in the frame and from which side>,
neutral light grey background, even light, no text, no logo, no watermark, not a real or famous person.
Vary <the features that must differ between pictures>.
The <subject> must be exactly correct.
Save each file as <slug>.png.

<slug-1>.png: <Title>. <Summary from the data>. <The 2 or 3 features that define this subject>.
<slug-2>.png: ...
```

- Take each subject line from the content data (title, summary, the defining fields). Do not write it from memory.
- Name the 2 or 3 features that define the subject. In the run, one picture did not show the named subject. A second try with a more exact prompt was correct.
- Give the same view for one page type, so that a list page looks even.

## 4. Prompt for a matched pair

A comparison needs two pictures in which only one thing differs. Two fresh pictures of "the same person" do not work for a small difference: in the run, 4 of 7 pairs failed, because the picture with the small feature did not show it.
Make the picture with the stronger feature first. Then make the second picture as an edit of the first.

```text
Make exactly two square images of the SAME <person or object>.
The <person or object> (use this exact description for both images): <full description, one time>.
Both images: realistic studio photo, <exact view>, light grey background, even soft light, same framing.
<The part that is the same in both images>.
Make image 1 first. Then make image 2 from image 1 as the reference image and change only <the part that differs>.
Image 1, save as <a>.png: <NAME A>. <Its 2 or 3 defining features>.
Image 2, save as <b>.png: <NAME B>. <Its 2 or 3 defining features, with what must not change>.
```

For a second try of one side, give the accepted picture as the input:

```text
Use reference.png as the input image. Keep the same <person or object>, view, light and background.
Change only <the part that differs>: <explicit description, with what must stay>.
Save as <b>.png.
```

- One Codex run for each pair. A pair took about 3 minutes with 4 runs in parallel.
- The edit keeps the same person or object. That is the reason to use it.

## 5. Reject rule

1. Make a contact sheet of all new pictures (one image with each picture and its file name).
2. Look at each picture against its data line. Reject a picture that does not show the named subject.
3. For a pair, look at the two pictures side by side. Reject the pair when the two do not differ in the way that the data says, or when the two are not the same person or object.
4. Make a rejected picture again one time, with a more exact prompt. If it is wrong again, leave the page without a picture.
5. Commit only after this check. Write the rejected files and the reason in the build notes.

Results of the run: 1 of 62 single pictures was rejected and made again. 4 of 7 pairs were rejected on the first try, and all 4 were accepted after the edit method.
The agent that made the pictures did this check, and the coordinating agent looked at a sample. A person with knowledge of the subject did not.

## 6. Convert and store

| Item        | Rule                                                                                         |
| ----------- | -------------------------------------------------------------------------------------------- |
| Format      | WebP                                                                                         |
| Size        | 800 × 800 px, under 150 KB (the run gave 34 to 80 KB)                                        |
| File name   | `<slug>.webp`. For a pair: `<pair>-<slug>.webp`                                              |
| Convert     | `sharp` in a scratch folder, or PHP GD (`imagewebp`), when the machine has no `cwebp` or ImageMagick |
| Place       | A CMS asset: `example-cms/public/assets/<type>/<file>.webp`. Not the static folder of the web app |
| Alt text    | In the asset meta file, `.meta/<file>.webp.yaml` (`data.alt`). A plain description of the picture |
| Entry field | The asset path in the entry's image field, and a boolean field such as `image_is_ai: true`   |

After you add picture files to a Statamic CMS:

```sh
php please assets:clear-cache
php please stache:refresh
php please assets:meta assets
```

`assets:meta` does not see new files before the first two commands. Then write the alt text in each meta file.

## 7. Label

- Show a visible label under each AI picture, for example "AI illustration". Drive it from the entry field, not from the template.
- Say on the About page how the pictures are made.
- Keep the picture `width` and `height` attributes, and give the first picture of a page `fetchpriority="high"`.

## Open points

- The file metadata label (the IPTC field Digital Source Type, value `trainedAlgorithmicMedia`) was not written in the run. Read the IPTC standard before you add that step.
- No person with knowledge of the subject checked the pictures of the run.
- The prompts of the run were kept in run notes only. Keep each prompt file next to the build notes, so that a picture can be made again.
