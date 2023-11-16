### What is Provenance?
I would suggest you read this GitHub blog post
[Introducing npm package provenance](https://github.blog/2023-04-19-introducing-npm-package-provenance)

### Configuration
Below is the config that we use within Lerna-Lite to publish on NPM with this feature enabled. Also note that in our case we also use OTP (One Time Password) and it was important to make it work with OTP as well. I'm sure there are many different ways to configure this feature and below is 1 way that we got it work to publish Lerna-Lite with provenance on NPM.

1. add `provenance` to `.npmrc` file
```js
provenance=true
registry-url=https://registry.npmjs.org/
```
2. add npm scripts
```json
{
  "scripts": {
    "ci:version": "lerna version --yes",
    "ci:publish": "lerna publish from-package --force-publish --yes"
  }
}
```
3. add GitHub Action workflow. 
Note: in our use case we use OTP (preferred), so we've split Version & Publish to avoid OTP becoming invalid once we reached the Publish command. If you're not using OTP then you could refactor the code and call Version & Publish in 1 command.
```yml
# publish-npm-beta.yml
name: 🏷️ Publish NPM Beta

on: workflow_dispatch

permissions:
  contents: write
  id-token: write

jobs:
  deploy-npm-beta:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - name: Clone repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 3
          token: ${{ secrets.GITHUB_TOKEN }}

      - if: ${{ github.event.pull_request.merged != true && contains('["ghiscoding"]', github.actor) != true }}
        name: Ensure current actor is allowed to run the workflow
        run: |
          echo "Error: Your GitHub username (${{ github.actor }}) is not on the allowed list of admins for this workflow"
          exit 1

      - name: Set NodeJS
        uses: actions/setup-node@v4
        with:
          registry-url: 'https://registry.npmjs.org/'
          node-version: 20

      - name: Install pnpm
        uses: pnpm/action-setup@v2
        with:
          version: 8
          run_install: false

      - name: Get pnpm store directory
        run: echo "STORE_PATH=$(pnpm store path --silent)" >> $GITHUB_ENV

      - name: Setup pnpm cache
        uses: actions/cache@v3
        with:
          path: ${{ env.STORE_PATH }}
          key: ${{ runner.os }}-pnpm-store-${{ hashFiles('**/pnpm-lock.yaml') }}
          restore-keys: |
            ${{ runner.os }}-pnpm-store-

      - name: Run pnpm install dependencies
        run: pnpm install

      - name: Run all workspace TSC builds
        run: pnpm build:full

      - name: Lerna Version 🏷️
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NODE_AUTH_TOKEN: ${{ secrets.NPM_AUTH_TOKEN }}
        run: |
          git config --global user.name "${{ github.actor }}"
          git config --global user.email "users.noreply.github.com"
          pnpm whoami
          pnpm run ci:version:beta

      # when you have OTP (One Time Password) enabled in NPM
      - name: OTP
        uses: step-security/wait-for-secrets@v1
        id: wait-for-secrets
        with:
          secrets: |
            OTP:
              name: 'OTP to publish package'
              description: 'OTP from authenticator app'

      - name: Lerna Publish 📦
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NODE_AUTH_TOKEN: ${{ secrets.NPM_AUTH_TOKEN }}
        run: |
          pnpm run ci:publish:beta --otp ${{ steps.wait-for-secrets.outputs.OTP }}
```

### Preview (print screens)
Below are print screens of what you should expect to see in your NPM package details after publishing with `--provenance`

![image](https://github.com/lerna-lite/lerna-lite/assets/643976/3aa90fa4-deb2-4250-a8e3-6b05d5e353b8)

![image](https://github.com/lerna-lite/lerna-lite/assets/643976/54c2bcef-1f62-4718-a94a-b738832887a5)
