# .github

Default files shared by the repositories of this account.

GitHub shows these files in any repository that has none of its own: the issue templates appear on the "New issue" page, and `SECURITY.md` appears in the Security tab of public repositories.

| Kind | File | When to use it |
|---|---|---|
| Feature or improvement | `.github/ISSUE_TEMPLATE/feature.md` | A new feature, an improvement or a milestone |
| Bug | `.github/ISSUE_TEMPLATE/bug.md` | Behaviour that differs from what is expected (steps to reproduce, expected, actual, impact) |
| Research | `.github/ISSUE_TEMPLATE/research.md` | An investigation whose question, method and decision rule are fixed before the results |
| Owner task | `.github/ISSUE_TEMPLATE/human.md` | Work that needs the owner's own action, such as signing in, paying or using a web page |
| Security policy | `SECURITY.md` | When you find a vulnerability. Do not open a public issue; send it through **Report a vulnerability** in the Security tab (private vulnerability reporting) |

Every issue template has the same sections: purpose, background, scope, plan, definition of done (each item with how to verify it), out of scope and references.
An issue is closed when every item of its definition of done has been verified.

This follows GitHub's documentation, [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

The contents of this repository are available under the [MIT License](LICENSE). `LICENSE` is not a default community health file, so each repository needs its own licence.
