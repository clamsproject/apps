---
layout: posts
classes: wide
title: "Gemma 4 TimeFrame Labeler (v0.1)"
date: 2026-12-18T17:19:02+00:00
---
## About this version

- Submitter: [keighrim](https://github.com/keighrim)
- Submission Time: 2026-12-18T17:19:02+00:00
- Prebuilt Container Image: [ghcr.io/clamsproject/app-gemma4-timeframe-labeler:v0.1](https://github.com/clamsproject/app-gemma4-timeframe-labeler/pkgs/container/app-gemma4-timeframe-labeler/v0.1)<button class="copy-btn" data-clip="ghcr.io/clamsproject/app-gemma4-timeframe-labeler:v0.1" title="Copy image tag" aria-label="Copy image tag">&#128203;</button>
- Release Notes

    (no notes provided by the developer)

## About this app (See raw [metadata.json](metadata.json))

**Assigns a new normalized label to each matching input TimeFrame using a Gemma 4 vision-language model run with llama.cpp from a GGUF file (experimental llama.cpp backend). All frames sampled from a TimeFrame are sent in a single prompt and yield one label. When a TimeFrame yields more than `maxImagesPerPrompt` frames (default 30), frames beyond that cap are discarded (the first `maxImagesPerPrompt` frames are kept) and a warning is logged; `imagesPerPromptMode` is ignored. Every model response and `labelSet` entry is normalized by stripping leading and trailing whitespace and punctuation, lowercasing, and replacing each run of internal whitespace with a single dash. When `labelSet` is given, responses outside the normalized set are dropped and no output TimeFrame is written for that input; when `labelSet` is empty, the normalized response is used as the label. Output view `labelset` metadata records the normalized `labelSet` when provided, or all labels produced in the view otherwise. The `prompt` parameter is required. A `model` runtime parameter selects the Gemma 4 size and quantization (default `ggml-org/gemma-4-E4B-it-GGUF:Q8_0`); see metadata.py for GPU memory requirements. The app runs its own llama-server process and needs the `llama-server` executable (included in the container image).**

- App ID: [http://apps.clams.ai/gemma4-timeframe-labeler/v0.1](http://apps.clams.ai/gemma4-timeframe-labeler/v0.1)
- App License: Apache 2.0
- Source Repository: [https://github.com/clamsproject/app-gemma4-timeframe-labeler](https://github.com/clamsproject/app-gemma4-timeframe-labeler) ([source tree of the submitted version](https://github.com/clamsproject/app-gemma4-timeframe-labeler/tree/v0.1)<button class="copy-btn" data-clip="https://github.com/clamsproject/app-gemma4-timeframe-labeler/tree/v0.1" title="Copy source URL" aria-label="Copy source URL">&#128203;</button>)
- Analyzer License: Apache 2.0


#### Inputs
(**Note**: "*" as a property value means that the property is required but can be any value.)

- [http://clams.ai/vocabulary/type/VideoDocument/v2](http://clams.ai/vocabulary/type/VideoDocument/v2) (required)
(of any properties)

- [http://clams.ai/vocabulary/type/TimeFrame/v6](http://clams.ai/vocabulary/type/TimeFrame/v6) (required)
    - _representatives_ = "?"
    - _label_ = "*"
    - _targets_ = "?"

    > TimeFrame annotations selecting which video segments to label. Frame selection within each segment is controlled by the universal `tfSamplingMode` parameter (see SDK docs). Filter by label with the `tfLabels` and `tfLabelIgnore` parameters.


#### Configurable Parameters
(**Note**: _Multivalued_ means the parameter can have one or more values.)

- `tfLabels`: optional, defaults to `[]`

    - Type: string
    - Multivalued: True


    > Label(s) of input TimeFrame annotations to label. By default (`[]`), all TimeFrames are processed regardless of label. When set, TimeFrames without a label are not processed.
- `tfLabelIgnore`: optional, defaults to `[]`

    - Type: string
    - Multivalued: True


    > Label(s) of input TimeFrame annotations to leave out, applied after `tfLabels`. TimeFrames without a label are never dropped by this list.
- `labelSet`: optional, defaults to `[]`

    - Type: string
    - Multivalued: True


    > Optional list of allowed output labels. Each entry is normalized (strip leading/trailing whitespace and punctuation, lowercase, collapse internal whitespace runs to a single dash). When set, responses outside the normalized set are dropped and no TimeFrame is written for that input. When empty, the normalized model response is kept as the label.
- `prompt`: required

    - Type: string
    - Multivalued: True


    > Required instruction sent to the model for labeling each TimeFrame. Must be non-empty.
- `systemPrompt`: optional, defaults to `Respond with only the label. Do not add explanation, Markdown, quotes, or extra text.`

    - Type: string
    - Multivalued: False


    > Optional system-role text prepended to the conversation. Empty by default.
- `promptMode`: optional, defaults to `turn-taking`

    - Type: string
    - Multivalued: False
    - Choices: `user-only`, **_`turn-taking`_**


    > How to interpret a multi-value ``prompt`` list. Has no effect when ``prompt`` has a single value. For semantics of each choice and worked examples, see https://clams.ai/clams-python/app-baseclasses.html#promptable-multiturn
- `maxNewTokens`: optional, defaults to `64`

    - Type: integer
    - Multivalued: False


    > Maximum number of new tokens generated per inference call. Forwarded to the backend's ``generate``-equivalent. Larger values grow the KV cache linearly and increase GPU memory usage; reduce if VRAM is constrained.
- `useReasoning`: optional, defaults to `false`

    - Type: boolean
    - Multivalued: False
    - Choices: **_`false`_**, `true`


    > Request the model's reasoning ("thinking") mode. Off by default. Honored only by apps whose backing model has a distinct reasoning mode; apps without one ignore it. When honored and enabled, the reasoning trace is split from the answer and stored in the ``modelReasoningTrace`` property of the output ``TextDocument`` (kept out of the document text). Reasoning is markedly slower and far more token-hungry: the whole trace is generated before the answer and drawn from the same budget capped by ``maxNewTokens``, so raise ``maxNewTokens`` substantially (thousands of tokens, not hundreds) when enabling this, or the trace may consume the entire budget and the answer be truncated or empty. Small reasoning models (as a rule of thumb, roughly 4B parameters and under) are especially prone to non-terminating "thinking loops" that exhaust the budget without producing an answer; validate termination per model before relying on it.
- `temperature`: optional, defaults to `0`

    - Type: number
    - Multivalued: False


    > Sampling temperature. The default ``0.0`` selects deterministic / greedy decoding for maximum reproducibility; override for sampled generation.
- `topP`: optional, defaults to `1`

    - Type: number
    - Multivalued: False


    > Nucleus-sampling cumulative probability cutoff. Only meaningful when ``temperature`` is greater than 0.
- `topK`: optional, defaults to `50`

    - Type: integer
    - Multivalued: False


    > Top-K sampling cutoff. Only meaningful when ``temperature`` is greater than 0.
- `maxImagesPerPrompt`: optional, defaults to `30`

    - Type: integer
    - Multivalued: False


    > Maximum number of sampled frames sent in the single prompt for one TimeFrame. Frames beyond this limit are discarded (the first `maxImagesPerPrompt` frames are kept) and a warning is logged. TimeFrames are never split into multiple prompts or outputs. Set to 0 to disable the cap.
- `imagesPerPromptMode`: optional, defaults to `max`

    - Type: string
    - Multivalued: False
    - Choices: **_`max`_**, `balanced`


    > Ignored by this app. Each TimeFrame is always sent as a single prompt, and frames beyond `maxImagesPerPrompt` are discarded.
- `model`: optional, defaults to `ggml-org/gemma-4-E4B-it-GGUF:Q8_0`

    - Type: string
    - Multivalued: False
    - Choices: `ggml-org/gemma-4-E2B-it-GGUF:Q8_0`, `ggml-org/gemma-4-E2B-it-GGUF:Q4_0`, `ggml-org/gemma-4-E2B-it-GGUF:BF16`, **_`ggml-org/gemma-4-E4B-it-GGUF:Q8_0`_**, `ggml-org/gemma-4-E4B-it-GGUF:Q4_0`, `ggml-org/gemma-4-E4B-it-GGUF:BF16`, `ggml-org/gemma-4-12B-it-GGUF:Q8_0`, `ggml-org/gemma-4-12B-it-GGUF:Q4_0`, `ggml-org/gemma-4-12B-it-GGUF:BF16`, `ggml-org/gemma-4-26B-A4B-it-GGUF:Q8_0`, `ggml-org/gemma-4-26B-A4B-it-GGUF:Q4_0`, `ggml-org/gemma-4-26B-A4B-it-GGUF:BF16`, `ggml-org/gemma-4-31B-it-GGUF:Q8_0`, `ggml-org/gemma-4-31B-it-GGUF:Q4_0`, `ggml-org/gemma-4-31B-it-GGUF:BF16`


    > Model to use for this request. Must be one of the model ids declared in this app's ``analyzer_versions``; the SDK pins the corresponding commit hash at load time. A model id is a Hugging Face repository, optionally followed by ``:<quantization>`` (e.g. ``org/repo-GGUF:Q8_0``). When the app ships a single model, this parameter defaults to it and can be omitted.
- `pretty`: optional, defaults to `false`

    - Type: boolean
    - Multivalued: False
    - Choices: **_`false`_**, `true`


    > The JSON body of the HTTP response will be re-formatted with 2-space indentation
- `runningTime`: optional, defaults to `true`

    - Type: boolean
    - Multivalued: False
    - Choices: `false`, **_`true`_**


    > The running time of the app will be recorded in the view metadata
- `hwFetch`: optional, defaults to `false`

    - Type: boolean
    - Multivalued: False
    - Choices: **_`false`_**, `true`


    > The hardware information (architecture, GPU and vRAM) will be recorded in the view metadata
- `tfSamplingMode`: optional, defaults to `representatives`

    - Type: string
    - Multivalued: False
    - Choices: **_`representatives`_**, `single`, `all`


    > Sampling mode for TimeFrame annotations. Has no effect when the app does not process TimeFrames. "representatives" uses all representative timepoints if present, otherwise skips the TimeFrame. "single" uses the middle representative if present, otherwise extracts an image from the midpoint of the start/end interval (midpoint is calculated by floor division of the sum of start and end). "all" uses all target timepoints if present, otherwise extracts all images from the time interval.


#### Outputs
(**Note**: "*" as a property value means that the property is required but can be any value.)

(**Note**: Not all output annotations are always generated.)

- [http://clams.ai/vocabulary/type/TimeFrame/v6](http://clams.ai/vocabulary/type/TimeFrame/v6)
    - _label_ = "*"
    - _targets_ = "?"
    - _representatives_ = "?"
    - _origins_ = "*"
    - _labelset_ = "*"

    > One TimeFrame annotation per accepted input TimeFrame, with the same `targets` and `representatives` as the source TimeFrame (view-qualified when referencing another view), the new normalized `label`, and `origins` containing the source TimeFrame ID. View `contains` metadata records `labelset` as the normalized `labelSet` when provided, or the sorted unique labels written in the view when `labelSet` is empty.
- [http://clams.ai/vocabulary/type/TimePoint/v5](http://clams.ai/vocabulary/type/TimePoint/v5)
    - _timeUnit_ = "milliseconds"
    - _timePoint_ = "*"

    > Optional output. Newly-created TimePoint annotations for images sampled from a TimeFrame interval without an existing backing TimePoint (see `tfSamplingMode`).
