Write a test suite for what we just built. I want more than a happy path:
- one test for the normal case
- one for each failure mode you can think of (bad input, missing data, a dependency being unavailable)
- one for the boundaries (empty, maximum size, off-by-one)

Then run the suite and show me the output.

Finally, review your own tests: is there any test here that would pass even if the feature were broken? If so, tell me which, and fix it.
