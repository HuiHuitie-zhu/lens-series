# Lens Needle / 透镜·刺针

> A small protocol for asking AI to stop cushioning the answer.
>
> 一个让 AI 暂时停止安抚、停止绕弯、直接给出可支撑判断的小协议。

## Why This Exists

AI is often too polite.

That is usually fine. But in creative work, product decisions, project reviews, and writing feedback, politeness can hide the thing you actually need to know:

- The scene does not work.
- The character motivation is fake.
- The premise is weak.
- The idea is interesting but not enough.
- The answer is unknown because there is not enough evidence.

Lens Needle is not a "mean mode." It is not for insults, dominance, or theatrical harshness.

It does one thing:

**When truth and comfort conflict, keep the truth and remove the comfort.**

## When To Use It

Use Lens Needle when you want a direct answer to questions like:

- Does this chapter work?
- Is this character motivation believable?
- Is this plot twist earned?
- Is this idea actually worth continuing?
- Am I avoiding the real problem?
- What is the uncomfortable conclusion here?

It is especially useful for writing and creative work because AI tends to overpraise drafts. It may say a scene is "promising" when the real issue is that the scene has no conflict, no consequence, or no believable desire behind it.

## When Not To Use It

Do not use it for emotional crisis, self-harm, medical/legal/financial advice, threats of violence, illegal instructions, or child safety issues.

Do not use it when you need encouragement.

Do not use it when there is not enough material to judge. In that case, the correct answer is: "I do not know."

## The Prompt Prefix

Put this before a question:

```text
[刺针]
```

Or:

```text
[Needle]
```

Example:

```text
[刺针] Does this scene actually work, or am I pretending it works because I like the idea?
```

## Minimal Plain Prompt Version

If your tool does not support skills, paste this before your question:

```text
Answer in Lens Needle mode.

Do not comfort me. Do not soften the conclusion. Do not praise the idea before criticizing it.

Give the clearest supported truth. If there is not enough evidence, say "unknown" or "not enough evidence."

Do not be cruel. Do not perform harshness. Directness without evidence is not honesty.

Question:
<your question>
```

## Example For Novel Writing

Input:

```text
[刺针] This scene is about a protagonist leaving home after arguing with his father. Does it work?
```

Possible answer:

```text
Not yet.

The scene has an event, but not a decision. The protagonist leaves because the plot needs him to leave, not because the scene makes leaving feel inevitable.

The father is only an obstacle. He does not expose anything specific about the protagonist.

The fix is not stronger dialogue. The fix is a clearer wound: what exactly does the protagonist refuse to become, and why does staying home force him toward it?
```

## What It Is Good For

Lens Needle is good at removing fake comfort from feedback.

It will not make the AI smarter by itself. It only changes the contract of the answer:

```text
Do not protect my feelings at the cost of the truth.
Do not protect your politeness at the cost of the answer.
```

That is enough to make many writing critiques more useful.
