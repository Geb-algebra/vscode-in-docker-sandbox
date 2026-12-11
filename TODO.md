# TODO

- [ ] Docker Sandboxes側でCodexのhost-managed認証proxyが改善されたら、このKitへ反映する。
  - ChatGPT認証としてアカウント情報を認識でき、usage表示やアカウントに紐づくplugin同期が利用できるか確認する。
  - 実tokenをsandboxへ渡さず、ホスト側で保持・更新し、sandbox間で利用できることを確認する。
  - sbx標準Codex Kitに追従し、不要になった `forced_login_method = "api"`、custom provider `sandboxd`、ダミー `auth.json`、standalone web searchの回避設定を整理する。
  - Codex CLIとVS Code拡張の両方で認証・Web検索を検証し、READMEの認証制約を更新する。
