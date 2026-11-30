Hi Aryan,

Thanks, your analysis is right. Do not disable the Microsoft sign-in page. Our dev instance uses enterprise login, and that is fine. Keep it as it is.

ASKTD-99 is only about mock identity. Mock identity must work only in the development environment. If someone turns it on (AUTH_MODE=mock) in any other environment, the app must stop at start-up with a clear error. The same if the environment name is empty or wrong. Today we only have the dev environment, but I am preparing SpruceX, and this check must be ready before the app runs there.

Please:
1. Do not change the UI. We test mock users with curl or Postman, by sending the X-Mock-User and X-Mock-Groups headers to the API.
2. Add one more test: mock identity is on, AUTH_MOCK_USER and AUTH_MOCK_GROUPS are set, and the environment name is not development (for example "sprucex"). The app must not start. You do not need a real SpruceX environment for this; just set the name in the test. This case is dangerous, because every request without a header would get that user.
3. In the docs note, write what you found about the UI, curl/Postman and AUTH_MOCK_USER / AUTH_MOCK_GROUPS.

Thanks,
Hesam
