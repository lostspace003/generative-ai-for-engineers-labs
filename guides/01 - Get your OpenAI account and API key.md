# Guide 01 - Get your OpenAI account and API key

## Purpose

Every demo, activity and lab in this course sends requests to OpenAI models. To do that, your code needs an account with credit on it and a secret key that proves the requests come from you. This guide gets you both, and sets a spending alert so there are no surprises.

## The idea in plain words

Think of the OpenAI platform as a utility, like electricity. You open an account, you put money on it, and you pay only for what you use. Your code does not log in with a password. It shows a long secret string instead. This string is called an **API key**.

The key works like a house key. Anyone who holds it can spend your credit. So you keep it private, and you never paste it into a notebook, a screenshot or a shared file.

The platform also keeps you from sending too much too fast. These ceilings are called **rate limits**. Your account sits in a **usage tier**, and the tier rises as you buy more credit over time.

## Steps

1. **Create your account.** Go to platform.openai.com and sign up. Confirm your email address and complete the sign-in. The OpenAI API platform is separate from a ChatGPT subscription. A ChatGPT plan does not give you API credit.
2. **Find your organization and project.** After sign-in, your account has an organization. Every organization includes a **Default project**, which cannot be deleted. You can use it, or create a project just for this course: open the project selector, choose **Create project**, give it a name such as `genai-engineering`, and select **Create**.
3. **Add billing and buy prepaid credit.** Open the billing page of your organization. Choose **Add payment details** and enter your payment information. Then choose an amount of credit to buy. The OpenAI Help Center states that the minimum purchase is $5 and the default amount is $10.
4. **Decide about auto recharge.** During setup, automatic recharge is switched on by default. It tops up your balance when it falls below a threshold you choose. For a course, many learners switch it off and buy credit by hand. Either choice works. Read the settings before you confirm.
5. **Create a project API key.** In your project settings, open **API keys** and select **+ Create new secret key**. Give the key a name, such as `genai-course-laptop`, and make sure it belongs to the project you chose in step 2.
6. **Copy the key once, right now.** The key is shown only once. OpenAI says you cannot view it again through your account; if you lose it, you create a new one. Paste it straight into your `.env` file (Guide 05 shows how). A key starts with `sk-`, for example `sk-...your-key...`.
7. **Set a spend alert, and optionally a hard limit.** In your project settings, open **Limits** and find the spend section. A **spend alert** sends you an email when spending reaches an amount you choose, and traffic keeps flowing. A **hard limit** stops requests once the monthly amount is reached; affected requests then fail with error 429. A small monthly limit, such as $10, with an alert at about 80 percent of it, is a sensible setup for this course.
8. **Look at your limits.** Your organization's limits page shows your current usage tier and the rate limits for each model. You do not need to change anything. It is useful to know where to look when you see a 429 error.

## What you should see

- A project in the project selector, either Default or the one you created.
- A credit balance above zero on the billing page.
- One API key listed under your project, showing only a short masked part of the key.
- A spend alert, and a hard limit if you set one, on the project limits page.

## Rate limits and usage tiers

The OpenAI documentation measures rate limits in several ways: requests per minute (RPM), requests per day (RPD), tokens per minute (TPM), tokens per day (TPD) and images per minute (IPM). You hit whichever limit comes first.

Your usage tier decides how high those limits are. You move up automatically as your total credit purchases grow. When this guide was checked, a total purchase of $5 moved an account above the entry tier. Tier names and amounts change from time to time, so check the rate limits page for the current table.

The course workload is small. It uses gpt-4o-mini and short inputs, so the entry tiers are enough. If a lab sends many requests in a loop, you may still see a short 429 "rate limit reached" error. Guide 07 explains what to do.

## What the course costs

The course uses gpt-4o-mini for almost every chat call (Module 10 sends one or two questions to gpt-4o, to show routing between a small and a large model) and text-embedding-3-large for embeddings. When this guide was checked, the OpenAI pricing page listed gpt-4o-mini at $0.15 per million input tokens and $0.60 per million output tokens, and text-embedding-3-large at $0.13 per million tokens. Prices change, so check the pricing page.

We measured the cost by counting the tokens of every call while all the notebooks ran. One complete run of every demo, every solution and every lab in this package used about 5 US cents (USD 0.05) of OpenAI credit. Your own experiments add to that, but a few dollars of prepaid credit is far more than the course needs. Lab 13 also uses about 5 Tavily search credits.

## Common mistakes

- **Using a ChatGPT subscription instead of API credit.** The API needs its own prepaid credit. Without it, calls fail with a 429 error about quota or credit.
- **Losing the key after creation.** The key is shown once. If you did not copy it, delete it and create a new one.
- **Pasting the key into code.** Keep it only in the `.env` file in the GENAI-ENG Labs folder. Never put it in a notebook cell, a screenshot, a chat message or a code repository.
- **Creating the key in one project and setting limits in another.** Keep the key, the alert and the limit in the same project.
- **One key for several people.** OpenAI recommends a unique key for each person.

## If your key leaks

Delete the key on the API keys page straight away, then create a new one and update your `.env` file. Check the usage page for calls you did not make.

---

### Checked against (checked 2026-12-10)

- https://developers.openai.com/api/docs/quickstart (redirect target of platform.openai.com/docs/quickstart) - checked 2026-12-10
- https://help.openai.com/en/articles/9186755-managing-your-work-in-the-api-platform-with-projects - checked 2026-12-10
- https://help.openai.com/en/articles/8264644-setting-up-and-managing-prepaid-api-billing - checked 2026-12-10
- https://help.openai.com/articles/5112595 (API key safety) - checked 2026-12-10
- https://developers.openai.com/api/docs/guides/spend-limits - checked 2026-12-10
- https://developers.openai.com/api/docs/guides/rate-limits - checked 2026-12-10
- https://developers.openai.com/api/docs/pricing - checked 2026-12-10
- The sign-up and API key pages on platform.openai.com need a sign-in and could not be read directly; the steps above follow the Help Center and documentation pages listed here.
