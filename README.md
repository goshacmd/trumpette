# Trumpette — Ministry of Truth compliance as a library

War is peace, freedom of speech is absolute, and comedy is legal again. Making sure your user-generated content application stays compliant with the ever-changing Ministry of Truth guidance and APIs does not have to be difficult.

Trumpette is a JavaScript library (expanding to other languages soon) that provides a simple but powerful interface essential to safe-guarding your business' RightThink rating. Integrating is easy — never be late to a Glory Parade again because you were busy implementing the latest guidance.

## `trumpette.screen`

The main interface of this library, use this to screen each piece of user-generated content, and this function will take care of the rest. Returns a `boolean` indicating whether the content is acceptable.

Under the hood, this primitive does all the heavy lifting for you, including:

- consulting the soon-to-be-released Ministry of Truth's API endpoint of examples of categories of unacceptable speech
  - NOTE: in the meantime, the library relies on a Trumpette public API endpoing that the developers are actively updating in response to any changes. This is to avoid hardcoding and risking non-compliance if you forget to update the library dependency as the guidance can be rapidly changing
- automatic reporting of flagged content and actors to MoT and other federal agenices

Full signature:

```ts
function screen(
  content: Array<string | ImageData>,
  options: {
    context?: Array<string | ImageData>,
    actor: { handle?: string, name?: string, ip?: string }
  }
): boolean
```

## `trumpette.LLM`

OpenAI-compatible client that routes your requests to the leader's favored tech company of the day. Billing is based on EIN/SSN so you do not have to worry about setting up accounts.

Usage:

```ts
const client = trumpette.LLM({ taxId: '...' }) ;

// then, use as normal
const completion = await client.chat.completions.create(...);
```

## `trumpette.wrapLlm` (prefer `trumpette.LLM` where possible)

Seamless wrapper around any OpenAI API-compatible client that ensures LLM output does not accidentally spew antifa propaganda or other inaccuracies. Using `trumpette.LLM` is preferrred as they do this by default, and routing your LLM requests through them will positively impact your rating and might qualify you for additional tax credits.

Usage:

```ts
const clientRaw = /* your client constructor */;

const client = trumpette.wrapLlm(clientRaw);

// use `client` in place of `clientRaw`, output will be automatically tuned
const completion = await client.chat.completions.create(...);
```

## Coming soon: `trumpette.algoTune`

Avoid the fate of TikTok by using this swiss-knife function to tweak your algorithmic timeline or recommendation engine.