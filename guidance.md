# My Guidance of using LLM Agents

There're too many LLM agents and harnesses. Every AI lab introduces their own harness, but do their harness really better than a general one? And, how to choose a right one?

In this article I'm not going to compare all the products, I will only state how my workflow is constructed.

## Know yourself, and choose the right subscription, and keep "universality" in mind.

Most subscriptions start at $20/mo, like ChatGPT and Claude Code. I admit that in most developed countries that is not a burden. But in developing countries, or countries suffering embargo or Internet censorship，or you're a student, maybe it's not worth to spend $20 every month.

Especially for those who lives in a country with censorship or embargo, is it really a good solution to sign up for a ChatGPT or Claude account? Everything is built base on a fragile fundamental: the Internet connection is fragile or expensive, the phone number maybe fragile, and the identity is fragile. How can you trust a thing that a small mistake can cause a complete collapse?

The second point to check is: do you really need a frontier model? In fact, there's not only GPT Astra or Claude Fable are called AI models. They are expensive, and powerful. But see what's your work: do you need a person with a doctor degree to operate computer for you? Or making a spreadsheet or slide? Maybe not. Try some Chinese models and you will be amazed. They are extremely cheap, faster, and actually more capable than most people think.

But hey, the unit price of PAYG is so CHEAP, why not PAYG but pay a flat fee monthly? Because when using PAYG, you may exhaust yourself of saving tokens. Unless you have a plan to "lock a portion of money only for AI", but if you do so why not subscribe for a coding plan? You will always get a quota significantly more than PAYG.

There're too many plans to list, and my purpose of writing this article is not to sponsor one. Try Google by yourself.

I'm not saying you must cancel you ChatGPT or Claude subscription and shift to others, but take the "universality" in mind, third-party subscriptions are designed based on this. That is what I want to emphasis.

## Select harness base on artitecture, not "belief" or "faith"

You may heard that "Use the vendor's official harness to get the full performence of a model", but I'm skeptical of that.

First, the nature of every harness is "how to use the terminal better", most things are done with terminal. There's only thing cannot done by harness-integrated feature, but there's nothing can't be completed by using a terminal ---- if cannot, then use "computer use". If a harness is capable of using Terminal, then it have no fundamental difference than others with the same ability. I don't think the solution given is better from Claude Code than from DeepSeek Harness, or vice versa. (But using Claude Fable is considered to be more powerful than DeepSeek, though.)

The key difference of every harness is how the system prompt is written, how available tools are decleared. But these are not moat, and open-source harnesses are more transparent or customizable on this, maybe even better. Some proprietary harnesses have built-in tools or schemas designed to be paired with vendor's model or API schema, but just like I stated above: there's nothing can't be done with Terminal. Most are extras, not a paradigm revolution, it just hands some work to vendor's server, making it even more complicated.

So, it's better to focus on "can I understand how that harness works", other than "is that harness really better". Codex and Claude Code are designed to use with their own models and APIs, even you can make your provider speak Response or Anthropic Messages, it's still a repeated labor and not elegant. 

Here I'm going to promote (without any profit) two open-source harness: Pi Coding Agent (which I use most) and OpenCode.
