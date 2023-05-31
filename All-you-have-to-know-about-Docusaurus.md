## Intro

Several months ago, we decided to move away from MkDocs. From then on it was looking forward to a new static site generator. In the end, Docusaurus emerged as the best candidate for this! It has been a long-term work, we've been working on the new project for months to make the transition as smooth as possible. Finally, the finish is there, from **Wednesday, May 31** we will launch our new Docusaurus site.

Sadly enough, the transition also means that you will get merge conflicts on any open PR that changes something on our documentation. We tried our best to merge as many PRs as possible before the transition. For those that couldn't be merged, we made a transition guide.
On this page, we will provide you with a comprehensive overview of the changes you can expect when migrating from MkDocs to Docusaurus for your documentation pages. As avid users of the CLI for Microsoft 365, we understand the importance of having a reliable and user-friendly documentation platform. With Docusaurus, we're able to use new possibilities to enhance the presentation. Whether you're a seasoned user of MkDocs or new to both platforms, this guide will equip you with the necessary knowledge to effectively navigate the changes and leverage the full potential of Docusaurus.

Fact: CLI for Microsoft 365 will now be completely JavaScript-based, how cool is that?


![Docusaurus icon](https://docusaurus.io/img/docusaurus.svg)

## Setting up Docusaurus locally

Just like with MkDocs, you can build and run our documentation site locally. The `docs` folder has an entirely new Node project with its own `package.json`. This also means that we have to restore the dependencies of this project by installing all modules. This can be done by navigating to the `docs` folder and running the command:

```sh
npm install
```

When this has been done, we have a simple one-liner to build and run the site locally (note that your terminal should also point to the `docs` folder here):

```sh
npm start
```

## Rebasing your PR with the latest version

It is very likely that your PR will suffer from merge conflicts when you made changes to any docs file. If this is the case, please do **NOT** just merge the main branch into your feature branch. This will cause us a lot of trouble when trying to merge your PR into the repository. To obtain the latest version of the code (with the Docusaurus project), make sure to rebase your branch with the latest main. This can be done as follows:

```sh
# Todo: Make sure your local main branch is up to date

git checkout my-feature-branch
git rebase main

# Todo: Fix version conflicts in VS Code and click 'Continue' when ready.

# We need to rewrite the history of git, so don't forget the --force!
git push --force
```

## Migrating MkDocs syntax to Docusaurus

Now the most important part is, what should I do to make my documentation page work in Docusaurus?

### File extension

Death to `md`, long live `mdx`! Docusaurus enables us to use `.mdx` extensions. This file type has some extra powers, it enables us to use our own JavaScript components in a Markdown file, how cool is that? While we don't need this feature for all documentation pages and `.md` files are still supported, we decided to use `.mdx` everywhere just so we are consistent.

<br />

**Action:** Change the extension of your documentation page from `.md` to `.mdx`.

### Options

Previously, we formatted the command's options in a definition list. We kinda liked how this displays all options in a clear way. However, we found out that Docusaurus doesn't support definition list syntax. Thanks to the extensibility of Docusaurus, we created our own component that takes command options as input and formats it to a definition list! Due to this change, we should wrap all options into an `md definition-list` tag. Important to note is that this is only necessary for command-specific options, not for global options.

New syntax:

````
```md definition-list
`--displayName <displayName>`
: The name to display in the address book for the user.

`--userName <userName>`
: The user principal name (someuser@contoso.com).

`--accountEnabled [accountEnabled]`
: Whether the account is enabled. Possible values: `true`, `false`. Default value is `true`.
```
````

<br />

**Action:** Surround command-specific options with ` ```md definition-list ` at the start and ` ``` ` at the end.

### Global options

Using MkDocs we used a simple one-liner to include global options on every page. Using Docusaurus we are making this a two-liner. We use the power of `mdx` to create a component of our global options that can be used on every page.

New syntax:

```tsx
// This import should be included at the top of the page
import Global from '/docs/cmd/_global.mdx';

## Options
//Command-specific options come here

<Global />
```

<br />

**Action:** Import the global component at the top of the page and place `<Global />` under the command-specific options.

### Admonitions

You probably know admonitions as a colorful type of content block used to draw attention to specific information or provide additional context within a documentation page or article. It is a way to highlight important points, warnings, tips, or notes for the readers.
Using Docusaurus, these admonitions will get a new look and feel, but also a new syntax is used.

New syntax:

```
:::info

To use this command you must be a Global administrator, User administrator or Privileged Authentication administrator

:::

:::note

After running this command, it may take a minute before the user is effectively created in the tenant.

:::

:::caution My super important warning

This is an admonition with a custom title. It will appear as a caution with a yellow background, but with `My super important warning` as title.

:::
```

Note that it's best practice to keep an empty line before and after the text.

Docusaurus has 5 types of admonitions you can choose from:

![image](https://github.com/pnp/cli-microsoft365/assets/11723921/9757735a-d76c-41d5-bfaa-bc20dc9c0d1d)

<br />

**Action:** Replace old MkDocs syntax with the new Docusaurus syntax.

### Tabs

We use tabs to display different types of responses for commands (`json`, `text`, `csv`, `markdown`), and also to distinguish different languages among code samples. The Docusaurus syntax is slightly different than what we used for MkDocs. First of all, we have to import 2 components in the page. After this, we can use the components on the page.

New syntax:

````tsx
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

## Response

<Tabs>
  <TabItem value="JSON">

  ```json
  // JSON response
  ```

  </TabItem>
  <TabItem value="Text">

  ```text
  // Text response
  ```

  </TabItem>
  <TabItem value="CSV">

  ```csv
  // CSV response
  ```

  </TabItem>
  <TabItem value="Markdown">

  ```md
  // Markdown response
  ```

  </TabItem>
</Tabs>

````

<br />

**Action:** Import the `Tabs` and `TabItem` components on the top of the page. Use `Tabs` to create a list and surround every response with a `TabItem` component.

### Navigation

Using MkDocs, we had to update the navigation on the left side to make sure that people could reach the page we just created. Great news, for all pages apart from the `Commands` pages this is no longer needed. Pages will be automatically included in the navigation! So if you are not migrating a command page, you can just skip this step.

For command pages, we chose to create our own navigation structure. Because command pages are not always sorted alphabetically, it was becoming difficult to change the order easily. Therefore we created our own navigation structure object. It works kinda similar to MkDocs, all you should do is add a link to a page and a title.

The structure of our left navigation is now stored in the file `docs/src/config/sidebars.js`. For example, command `aad user add` would look like this:

New syntax:

```json
{
  "Azure Active Directory (aad)": [
    {
      "user": [
        {
          "type": "doc",
          "label": "user add",
          "id": "cmd/aad/user/user-add"
        }
      ]
    }
  ]
}
```

Note that we don't add the file extension to the path like we did in MkDocs.

**Action:** Add your navigation label to file `docs/src/config/sidebars.js`, only when adding a command page. For other pages, you can ignore this step.

### TL;DR

If you are looking for a brief checklist of what you should change, look no further!

- [ ] [Update file extension](#file-extension)
- [ ] [Update options](#options) (for command pages only)
- [ ] [Update global options](#global-options) (for command pages only)
- [ ] [Update admonitions](#admonitions)
- [ ] [Update tabs](#tabs)
- [ ] [Update the navigation](#navigation) (for command pages only)