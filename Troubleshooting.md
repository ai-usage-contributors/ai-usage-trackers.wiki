# Troubleshooting

## The widget asks for an agreement

Open **Settings → Tools → AI Usage Trackers → General**. Review the disclosure
and privacy policy, select **I agree to local usage processing**, and apply the
change. To withdraw agreement, clear the checkbox and apply. Saved history is
retained.

## A tracker shows no usage

1. In **General**, check that **Track usage** is enabled for the vendor.
2. In **Trackers**, check that the tracker uses the intended account and period.
3. For custom sources or additional accounts, check **Advanced → Accounts and
   usage sources**. Confirm that the configured sources belong to the account.
4. Choose **Refresh Now** in the widget menu. Open **Usage Info** from the info or
   warning icon to inspect the tracker period and any warnings.

Codex looks for local logs automatically after agreement. For experimental Claude
and Antigravity setup, use **Setup instructions…** in the plugin and follow the
[account setup guide](https://github.com/ai-usage-contributors/ai-usage-trackers/blob/master/README.md#get-started).

## The widget shows a warning

In **Usage Info**, check **Warnings** and **Log Integrity**. Use **Update View**
to refresh the open view. Warnings clear automatically when the plugin detects
that the issue has gone away.

If you still need help, use the [issue chooser](https://github.com/ai-usage-contributors/ai-usage-trackers/issues/new/choose).
Use the [security policy](https://github.com/ai-usage-contributors/ai-usage-trackers/security/policy)
for private vulnerability reporting. Keep raw logs, prompts, and credentials out
of public reports.
