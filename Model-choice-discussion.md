https://chatgpt.com/c/6a1ccd97-f074-83ea-aeb4-383d5685504c

### TLDR (discussion follows below)
- Prompt 1: Resume → Aptitude JSON
Model: Qwen3-14B Instruct (HF API)

- Prompt 2: Aptitudes → Job ranking
Model: same or slightly smaller Qwen variant

Qwen-style instruction models are unusually strong at exactly what you’re doing:

- structured JSON output
- multi-step reasoning from documents
- extracting latent traits (like “aptitudes”)
- following complex prompts without drift
- handling long-ish inputs (resumes)

---

## Option 1: General-purpose embedding model + aptitude taxonomy

Use a strong embedding model such as:

[BAAI/bge-large-en-v1.5](https://huggingface.co/BAAI/bge-large-en-v1.5?utm_source=chatgpt.com) \
[BAAI/bge-small-en-v1.5](https://huggingface.co/BAAI/bge-small-en-v1.5?utm_source=chatgpt.com) \
[intfloat/e5-large-v2](https://huggingface.co/intfloat/e5-large-v2?utm_source=chatgpt.com)

Then create aptitude descriptions like:
```
[
  {
    "name": "Systems Thinking",
    "description": "Ability to understand complex systems, dependencies, architecture, and interactions."
  },
  {
    "name": "Technical Leadership",
    "description": "Guiding technical decisions, mentoring developers, coordinating engineering efforts."
  }
]
```
Embed:

entire resume
aptitude descriptions

Then compute cosine similarity.

This is very similar to the "resume → aptitude profile" workflow you've already been developing, except using embeddings instead of prompting. It is also much easier to explain and tune. The research literature on resume-job matching increasingly uses embedding approaches for this reason.

## Option 2: Instructor models

I think this may actually fit your use case best.

Try:

[hkunlp/instructor-large](https://huggingface.co/hkunlp/instructor-large?utm_source=chatgpt.com) \
[hkunlp/instructor-xl](https://huggingface.co/hkunlp/instructor-xl?utm_source=chatgpt.com)

These models accept instructions such as:

[
  "Represent this resume for aptitude analysis:",
  resume_text
]

and

[
  "Represent this aptitude description:",
  aptitude_text
]

They often outperform generic embeddings when the task is unusual or domain-specific.

## Models I'd avoid

I would not build on:

- resume-job-matcher models
- ATS scorer models
- resume ranking models

such as:

anass1209/resume-job-matcher-all-MiniLM-L6-v2 \
Om-Shandilya/resume-matcher-bert \
JobBERT variants

---

<div class="qMYqUG_convSearchResultHighlightRoot"><div class="" data-turn-id-container="4fd3ab06-49aa-42c6-8459-9ec94d998ad4" data-is-intersecting="true"><section class="text-token-text-primary w-full focus:outline-none has-data-writing-block:pointer-events-none [&amp;:has([data-writing-block])&gt;*]:pointer-events-auto R6Vx5W_threadScrollVars scroll-mb-[calc(var(--scroll-root-safe-area-inset-bottom,0px)+var(--thread-response-height))] scroll-mt-(--header-height)" dir="auto" data-turn-id="4fd3ab06-49aa-42c6-8459-9ec94d998ad4" data-turn-id-container="4fd3ab06-49aa-42c6-8459-9ec94d998ad4" data-testid="conversation-turn-11" data-scroll-anchor="false" data-turn="user"><div class="text-base my-auto mx-auto pt-12 [--thread-content-margin:var(--thread-content-margin-xs,calc(var(--spacing)*4))] @w-sm/main:[--thread-content-margin:var(--thread-content-margin-sm,calc(var(--spacing)*6))] @w-lg/main:[--thread-content-margin:var(--thread-content-margin-lg,calc(var(--spacing)*16))] px-(--thread-content-margin)"><div class="[--thread-content-max-width:40rem] @w-lg/main:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col"><div class="flex max-w-full flex-col gap-4 grow"><div data-message-author-role="user" data-message-id="4fd3ab06-49aa-42c6-8459-9ec94d998ad4" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal outline-none keyboard-focused:focus-ring [.text-message+&amp;]:mt-1"><div class="flex w-full flex-col gap-1 empty:hidden items-end rtl:items-start"><div class="user-message-bubble-color corner-superellipse/0.98 relative min-w-0 overflow-hidden rounded-[22px] px-4 py-2.5 leading-6 max-w-(--user-chat-width,70%)"><div class="max-w-full min-w-0 [overflow-wrap:anywhere] whitespace-pre-wrap">Previously you suggested the following:

hkunlp/instructor-large
hkunlp/instructor-xl</div></div></div></div></div><div class="z-0 flex justify-end"></div></div></div></section></div><div class="" data-turn-id-container="request-WEB:349b1b14-1fdf-4ba0-a187-47d3c5653b04-89" data-is-intersecting="true"><section class="text-token-text-primary w-full focus:outline-none has-data-writing-block:pointer-events-none [&amp;:has([data-writing-block])&gt;*]:pointer-events-auto R6Vx5W_threadScrollVars scroll-mb-[calc(var(--scroll-root-safe-area-inset-bottom,0px)+var(--thread-response-height))] scroll-mt-[calc(var(--header-height)+min(200px,max(70px,20svh)))]" dir="auto" data-turn-id="request-WEB:349b1b14-1fdf-4ba0-a187-47d3c5653b04-89" data-turn-id-container="request-WEB:349b1b14-1fdf-4ba0-a187-47d3c5653b04-89" data-testid="conversation-turn-12" data-scroll-anchor="false" data-turn="assistant"><div class="text-base my-auto mx-auto pb-10 [--thread-content-margin:var(--thread-content-margin-xs,calc(var(--spacing)*4))] @w-sm/main:[--thread-content-margin:var(--thread-content-margin-sm,calc(var(--spacing)*6))] @w-lg/main:[--thread-content-margin:var(--thread-content-margin-lg,calc(var(--spacing)*16))] px-(--thread-content-margin)"><div class="[--thread-content-max-width:40rem] @w-lg/main:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col agent-turn"><div class="flex max-w-full flex-col gap-4 grow"><div data-message-author-role="assistant" data-message-id="5b1d4eff-0c3e-449d-b5b5-acbbc7d16610" dir="auto" data-message-model-slug="gpt-5-5" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal outline-none keyboard-focused:focus-ring [.text-message+&amp;]:mt-1" data-turn-start-message="true" tabindex="0"><div class="flex w-full flex-col gap-1 empty:hidden"><div class="markdown prose dark:prose-invert wrap-break-word w-full dark markdown-new-styling"><p data-start="0" data-end="60">Good catch. The difference is that we've clarified the task.</p>
<p data-start="62" data-end="105">Earlier, I was thinking along the lines of:</p>
<pre class="overflow-visible! px-0!" data-start="107" data-end="167"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Resume</span><br><span>   ↓</span><br><span>Embedding Model</span><br><span>   ↓</span><br><span>Aptitude Vector</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="169" data-end="359">In that architecture, <strong data-start="191" data-end="211">Instructor-Large</strong> and <strong data-start="216" data-end="233">Instructor-XL</strong> make a lot of sense. They're embedding models specifically designed to produce representations based on instructions such as:</p>
<blockquote data-start="361" data-end="409">
<p data-start="363" data-end="409">"Represent this resume for aptitude analysis."</p>
</blockquote>
<p data-start="411" data-end="413">or</p>
<blockquote data-start="415" data-end="455">
<p data-start="417" data-end="455">"Represent this aptitude description."</p>
</blockquote>
<p data-start="457" data-end="485">That's why I suggested them.</p>
<p data-start="487" data-end="550">However, after our discussion, your actual current workflow is:</p>
<pre class="overflow-visible! px-0!" data-start="552" data-end="613"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Resume</span><br><span>   ↓</span><br><span>LLM Prompt</span><br><span>   ↓</span><br><span>Aptitude Profile JSON</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="615" data-end="693">That is a <strong data-start="625" data-end="669">reasoning and structured extraction task</strong>, not an embedding task.</p>
<p data-start="695" data-end="724">The distinction is important:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Model Type | Example | Produces
-- | -- | --
Embedding model | Instructor-Large | Vector
Instruction LLM | Qwen3, Llama, Gemma | Text / JSON

</div></div>
<p data-start="904" data-end="944">Instructor-Large won't naturally output:</p>
<pre class="overflow-visible! px-0!" data-start="946" data-end="1052"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "aptitudes": [</span><br><span>    {</span><br><span>      "name": </span><span class="ͼz">"Systems Thinking"</span><span>,</span><br><span>      "evidence": [...]</span><br><span>    }</span><br><span>  ]</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1054" data-end="1134">Its purpose is to produce a vector representation that another system would use.</p>
<p data-start="1136" data-end="1192">Qwen, Llama, Gemma, etc. can produce that JSON directly.</p>
<p data-start="1194" data-end="1209">So I would say:</p>
<ul data-start="1211" data-end="1429">
<li data-section-id="1j01cnx" data-start="1211" data-end="1303">
<strong data-start="1213" data-end="1272">For your current Prompt 1 ("Resume → Aptitude Profile")</strong>: use an instruction-tuned LLM.
</li>
<li data-section-id="11rye5j" data-start="1304" data-end="1429">
<strong data-start="1306" data-end="1352">For a future "aptitude embedder" component</strong>: Instructor-Large remains one of the more interesting models to investigate.
</li>
</ul>
<p data-start="1431" data-end="1524">In fact, I suspect the confusion comes from the fact that your project contains <em data-start="1511" data-end="1517">both</em> ideas:</p>
<ol data-start="1526" data-end="1635">
<li data-section-id="1nq296v" data-start="1526" data-end="1578">
<strong data-start="1529" data-end="1552">Aptitude extraction</strong> (what you're doing today)
</li>
<li data-section-id="1z0xrtv" data-start="1579" data-end="1635">
<strong data-start="1582" data-end="1611">Aptitude embedding/search</strong> (what you may do later)
</li>
</ol>
<p data-start="1637" data-end="1686">The Instructor models fit #2 much better than #1.</p>
<p data-start="1688" data-end="1721">If your goal right now is simply:</p>
<blockquote data-start="1723" data-end="1799">
<p data-start="1725" data-end="1799">"Give me a Hugging Face model that can read a resume and infer aptitudes."</p>
</blockquote>
<p data-start="1801" data-end="1975" data-is-last-node="" data-is-only-node="">then I would no longer recommend Instructor-Large as my first choice. I'd recommend a capable instruction-following LLM and evaluate it against your existing aptitude prompt.</p></div></div></div></div><div class="z-0 flex min-h-[46px] justify-start"></div><div class="mt-3 w-full empty:hidden"><div class="text-center"></div></div></div></div></section></div></div><div aria-hidden="true" class="pointer-events-none -mt-px h-px translate-y-[calc(var(--scroll-root-safe-area-inset-bottom)-14*var(--spacing))]"></div>