magent.el is an Emacs Lisp AI coding agent built on gptel.
It provides intelligent code assistance by integrating with LLMs
via gptel's multi-provider backend system.

Features:
- LLM integration via gptel (Anthropic, OpenAI, Ollama, Gemini, etc.)
- File operations (read, write, edit, grep, glob)
- Shell command execution
- Streaming responses
- Session management with conversation history
- Optional agent-shell and agent-chat frontends via in-process ACP
- Agent system with specialized agents and permission control

Agent System:
- Built-in agents: build (default), plan, explore, general, compaction,
  title, summary
- Permission-based tool access control per agent
- Custom agent support via .magent/agent/*.md files
- Agent selection per session

Configuration:
LLM provider, model, and API key are managed by gptel.
Magent-specific settings are in the `magent' customize group.

  M-x customize-group RET magent RET

Usage:
  M-x magent-start                    - Open Magent in agent-shell
  M-x agent-chat                      - Select Magent in agent-chat

Install your preferred frontend separately.  To add Magent to the generic
agent-shell picker, call `magent-agent-shell-ensure-config'.

Setup:
1. Configure gptel with your provider and API key:
   (setq gptel-backend
         (gptel-make-anthropic
          "Claude" :key 'gptel-api-key-from-auth-source))
   or set the ANTHROPIC_API_KEY / OPENAI_API_KEY environment variable.
