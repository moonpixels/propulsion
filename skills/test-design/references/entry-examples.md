# Choose the supported entry

## HTTP and domain rules

For profile persistence, exercise the route, validation, application code and database together. Replacing storage with a mock hides a broken write.

```js
// Before
await handler(input, mockProfiles);
expect(mockProfiles.save).toHaveBeenCalledWith(input);

// After
const saved = await client.patch('/profile', { name: 'Ada' });
expect(saved.status).toBe(200);
expect(await client.getJson('/profile')).toMatchObject({ name: 'Ada' });
```

For a critical pricing policy with dozens of combinations, exercise representative checkout behaviour through HTTP. Test the remaining meaningful combinations directly through the policy's stable domain operation. Keep private helpers private.

## Components

Use the project's lightweight renderer and user interactions. For a form that displays confirmation, observe the outcome through accessible roles. Await completion.

```js
// Before
form.instance.submit();
expect(onSubmit).toHaveBeenCalled();

// After, with the real form mounted in the test environment.
await user.click(screen.getByRole('button', { name: 'Save' }));
expect(await screen.findByText('Profile saved')).toBeVisible();
```

If persistence is the promise, read the saved value too. Avoid fixed sleeps, implementation selectors and unsolicited end-to-end browser suites.

## Commands, jobs and libraries

- For a CLI export, invoke the command with supported arguments in an isolated directory. Check exit status and exported data. A parser test alone misses command wiring.
- For a queued deletion, verify dispatch where required. Run the registered job separately to verify an obsolete file disappears and a reused file survives. Dispatch alone cannot prove either outcome.
- For a library, call its supported API directly. A parser's public result can be tested without pinning the internal token stream.
