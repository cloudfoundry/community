# Set up the JuiceFS release GitHub App

The release app lets the `cloudfoundry/juicefs-release` workflow commit generated
BOSH release metadata directly to `main`. It bypasses the pull request requirement
only on that branch. The existing review policy and working-group bot allowance
remain in effect. The app does not need permission to administer the repository.

## Register and install the app before merging the policy change

1. A `cloudfoundry` organization owner or [GitHub App manager](https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/adding-and-removing-github-app-managers-in-your-organization)
   should open [the organization's GitHub App settings](https://github.com/organizations/cloudfoundry/settings/apps)
   and select **New GitHub App**. Follow [GitHub's registration instructions](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app).
2. Set **GitHub App name** to `cf-juicefs-release` and **Homepage URL** to
   `https://github.com/cloudfoundry/juicefs-release`. Clear **Active** under
   **Webhook** and leave the callback URL and event subscriptions empty. Under
   **Where can this GitHub App be installed?**, choose **Only on this account**.
3. Under **Repository permissions**, set **Contents** to **Read and write**.
   Leave the other permissions unset; GitHub includes **Metadata: Read**.
   **Contents** covers pushing the generated metadata and [creating releases](https://docs.github.com/en/rest/releases/releases#create-a-release).
4. From the app settings, select **Install App**, choose `cloudfoundry`, select
   **Only select repositories**, then select **juicefs-release** and install.
   See [Installing your own GitHub App](https://docs.github.com/en/apps/using-github-apps/installing-your-own-github-app).
   Confirm the app slug is `cf-juicefs-release`; if the name is unavailable,
   update `RELEASE_APP_SLUG` in [the org management workflow](../.github/workflows/org-management.yml)
   to match the actual slug before merging.

## Give the release workflow access to the app

1. Copy the **Client ID** from the app's settings. Under **Private keys**, select
   **Generate a private key** and download the PEM file. See [Managing private
   keys for GitHub Apps](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/managing-private-keys-for-github-apps).
2. In `cloudfoundry/juicefs-release`, open **Settings → Environments → final-release**.
   [Configure the environment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
   to allow deployments only from `main`. Add the Client ID as an environment
   variable named `RELEASE_APP_CLIENT_ID` and the complete PEM as an
   [environment secret](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
   named `RELEASE_APP_PRIVATE_KEY`. Keep the PEM out of Git and out of the
   Community repository's secrets.
3. In the [JuiceFS release workflow](https://github.com/cloudfoundry/juicefs-release/pull/7),
   use [actions/create-github-app-token](https://github.com/actions/create-github-app-token#usage)
   with those `client-id` and `private-key` inputs and `permission-contents: write`.
   With `owner` and `repositories` omitted, the action scopes the token to the
   current repository. Use its short-lived installation token for the metadata
   push and GitHub release. The GCS identity is configured separately.

## Verify the policy and enable the direct-push workflow

After the Community PR merges, check the `branchprotector-cloudfoundry` job in
[Sync Github Organization Settings](https://github.com/cloudfoundry/community/actions/workflows/org-management.yml).
It uses the **existing org management app**, which already administers branch
protection, to apply the [GitHub branch protection API](https://docs.github.com/en/rest/branches/branch-protection#update-pull-request-review-protection)
update. Confirm that `cf-juicefs-release` is listed under the PR bypass allowance
for `main`, and that the existing review requirements still apply. A repository
admin can verify this in **Settings → Branches** or with:

```sh
gh api repos/cloudfoundry/juicefs-release/branches/main/protection/required_pull_request_reviews \
  --jq '{required_approving_review_count, require_code_owner_reviews, apps: [.bypass_pull_request_allowances.apps[].slug]}'
```

Enable the direct-push release workflow only after that check passes. If the
exception is retired, remove its reconciliation step and remove the app from the
branch's bypass allowance. To immediately revoke release access, uninstall the
app from JuiceFS and delete the environment secret.
