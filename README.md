Helicone LLM Gateway Add-on for Splunk

**Download:** [helicone-llm-gateway-add-on-for-splunk_110.tgz](https://github.com/zmour/TA-helicone_for_splunk/releases/latest)
Version 1.1.0 - Author: Ali Zemour (ali.zemour@gmail.com)

Collects the LLM requests logged by Helicone (provider, model, status, tokens, cost, latency, user, custom properties) through the vendor REST API (https://docs.helicone.ai/rest/request/post-v1requestquery). Events are written as JSON (`sourcetype=helicone:request`); each input keeps a checkpoint so nothing is collected twice, retries 429 and 5xx errors with backoff, and sends every call through the add-on proxy. The API key is stored encrypted in Splunk and never written to events or logs.

INSTALLATION
Install on a heavy forwarder or on the search head (Splunk Cloud: IDM or Victoria search head). Add an account with the vendor API key, set the proxy if needed, then create an input.

USAGE
- `sourcetype=helicone:request`: llm requests.
- Default interval: 5 minutes for event logs, 1 hour for analytics.

CONFIGURATION
Configuration page (Splunk add-on standard): Account (secrets are stored encrypted in Splunk), Proxy (used by every outbound request), Logging (log level).

SUPPORT
Developer supported: ali.zemour@gmail.com

RELEASE NOTES
1.1.0
- New icons.

## License

Apache-2.0. Bundled libraries keep their own license.
