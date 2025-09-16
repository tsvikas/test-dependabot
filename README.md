# Dependabot Security-Only Updates Test

This project tests Dependabot's security-only update configuration for `uv.lock` files.

## Test Dependencies

- **Flask 0.12.4** - Has known security vulnerability (CVE-2018-1000656)
- **Requests 2.20.0** - Outdated but secure version
- **Click 7.0** - Outdated but secure version

## Expected Behavior

With `open-pull-requests-limit: 0`, Dependabot should:
- ✅ Create PRs for Flask security vulnerability
- ❌ Skip updating Requests and Click (outdated but secure)

## Manual Testing

1. Push this repo to GitHub
2. Enable Dependabot security updates
3. Go to **Insights > Dependency Graph > Dependabot**
4. Click **"Check for updates"** to manually trigger
5. Verify only security-related PRs are created

## Configuration

The `.github/dependabot.yml` file configures:
- Security-only updates via `open-pull-requests-limit: 0`
- Groups all security updates together
- Daily schedule for checking
- Proper labels for tracking