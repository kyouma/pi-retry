# pi-retry

Adds `/retry` to the [Pi coding agent](https://github.com/earendil-works/pi-coding-agent). Retry the last failed or aborted response on the current session branch without adding a new user message.

## Install

```bash
pi install git:github.com/kyouma/pi-retry
```

Or try it for one session without installing:

```bash
pi -e git:github.com/kyouma/pi-retry
```

If you previously copied `extensions/retry.ts` from [pi-toolkit](https://github.com/kyouma/pi-toolkit) into your Pi extensions directory, remove that copy to avoid loading the command twice. Run `/reload` in an open Pi session after installing.

## Usage

After a response fails or you stop it with Escape, wait for Pi to become idle and type `/retry`. The command takes no arguments and does nothing if the latest message on the active branch is not a failed or aborted response.
