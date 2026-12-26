# Edit a product photo with GPT Image 2.6

<!-- adc-guide-date=2026-12-26 -->

You have an approved product photo, but the tabletop color doesn't match a new campaign. Use Flare to preview a color direction, then use Sunburst on the **original** photo for a delivery candidate. Starting both edits from the original makes it easier to spot drift in the packaging, label, and lighting.

## Prerequisites

- A local `input.png` you have permission to edit. For this example, use a square product photo (ideally 1024×1024) with a clear tabletop and a visible label.
- `curl`, `jq`, and an Ace Data Cloud credential that can access image edits. Load the key into `ACEDATA_API_KEY` from your secret store; don't put it in a script or shell history. See the [applications console](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=gpt_image_edits_readme_api_key) to find the key.
- Running the live commands can incur charges. No live generation was run to validate this guide; the example uses the documented request and response format.

## 1. Make a fast preview

Run this from the directory containing `input.png`. For local files, use multipart form data (`curl --form` sets the content type and boundary automatically). This example asks for one static PNG and stores the JSON separately from the image.

```bash
set -eu
: "${ACEDATA_API_KEY:?Load your Ace Data Cloud key first}"
test -s input.png

prompt='Change only the visible tabletop to matte pale blue. Preserve the product silhouette, exact label lettering, product position, camera angle, background, lighting, and contact shadow. Do not add props or text.'

edit_photo() {
  model=$1
  quality=$2
  response=$3
  curl --silent --show-error --fail-with-body --max-time 300 \
    --output "$response" \
    'https://api.acedata.cloud/openai/images/edits' \
    --header "Authorization: Bearer ${ACEDATA_API_KEY}" \
    --form "model=$model" \
    --form "quality=$quality" \
    --form 'image=@input.png;type=image/png' \
    --form "prompt=$prompt" \
    --form 'size=1024x1024' \
    --form 'output_format=png' \
    --form 'response_format=url' \
    --form 'n=1'
  jq -er '.data[0].url | select(type == "string" and startswith("https://"))' "$response"
}

preview_url=$(edit_photo gpt-image-2.6-flare low preview.json)
curl --fail --silent --show-error --location --max-time 60 \
  --output preview.png "$preview_url"
```

On success, `preview.json` contains an image URL in `data[0].url` and `preview.png` contains the downloaded draft. The download does not send the API credential. Open `preview.png` alongside `input.png`: does the new color work, and does the shadow still look attached to the product? If the color is wrong, tighten the prompt before paying for a final render. A low-quality preview is a way to test direction, not a latency guarantee.

## 2. Make a delivery candidate

In the same shell, keep the approved prompt and reuse the function. It still reads `input.png`, not `preview.png`.

```bash
final_url=$(edit_photo gpt-image-2.6-sunburst high final.json)
curl --fail --silent --show-error --location --max-time 60 \
  --output final.png "$final_url"
```

Review `final.png` at 100%. Reject it if the label lettering, product proportions, framing, or contact shadow changed. A prompt is not a pixel lock. If the change needs tighter spatial guidance, see the official guide's **Markup-Guided Editing** section: for GPT Image 2.6 static edits, a separate transparent PNG of the same dimensions can indicate the region to change. Don't combine `markup` with a `mask` or GIF output.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `400` | Check the full model ID (not `gpt-image-2.6`), multipart file field `image`, and the supported dimensions and parameter combinations. |
| `401` | Check that the credential is for the right application and is passed as a Bearer token. |
| `429` | Reduce request frequency. Avoid launching a batch of retries. |
| Timeout or `504` | Don't blindly repeat a potentially billable POST: the service may have accepted it. For long jobs, plan for the documented asynchronous callback and persist the task ID. |
| No `data[0].url` | Inspect the saved response for an error or task ID. A task acknowledgement isn't a finished image. Share `trace_id` with support if present, never the key. |

## Sources

- Ace Data Cloud: [GPT Image 2.6 launch and editing workflow](https://platform.acedata.cloud/blog/gpt-image-2-6-launch-faster-generation-precise-editing?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=gpt_image_edits_readme_source_blog) — source for the Flare/Sunburst workflow.
- Ace Data Cloud: [Images Edits integration guide](https://platform.acedata.cloud/documents/openai-images-edits-integration?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=gpt_image_edits_readme_docs) — multipart fields, model IDs, output parameters, and troubleshooting.
- Ace Data Cloud: [Flare pricing](https://platform.acedata.cloud/models/gpt-image-2.6-flare?m=image&utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=gpt_image_edits_readme_pricing) and [Sunburst pricing](https://platform.acedata.cloud/models/gpt-image-2.6-sunburst?m=image&utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=gpt_image_edits_readme_pricing) — check the rates for your model and billing route before running.
