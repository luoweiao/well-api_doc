# well-api_doc
well API的文档配置说明

## codex的config.toml配置
```
model = "gpt-5.5"
model_provider = "cm"
review_model = "gpt-5.4"
personality = "none"
model_reasoning_effort = "medium"
plan_mode_reasoning_effort = "xhigh"
model_reasoning_summary = "detailed"
model_verbosity = "medium"
model_supports_reasoning_summaries = true
approval_policy = "on-request"
allow_login_shell = true
sandbox_mode = "workspace-write"
cli_auth_credentials_store = "file"
chatgpt_base_url = "https://chatgpt.com/backend-api/"
mcp_oauth_credentials_store = "auto"
check_for_update_on_startup = true
web_search = "live"
approvals_reviewer = "user"
service_tier = "fast"

[model_providers.cm]
approval_policy = "on-request"
sandbox_mode = "workspace-write"
web_search = "live"
name = "OpenAI"
base_url = "找我获取"
wire_api = "responses"
```
## codex的auth.json配置
```
{
  "OPENAI_API_KEY": "你的APIKEY",
  "auth_mode": "apikey"
}
```
