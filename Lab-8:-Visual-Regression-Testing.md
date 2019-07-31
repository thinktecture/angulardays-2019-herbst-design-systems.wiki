_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-7`_


- [x] sign up for a free account at percy.io

Sign up for the free tier and choose an organization name, as well as a project name. You will then be presented with a token. Copy this token and save it for later.

[[lab-8-project-creation.png]]

You can now either follow the setup guide or just continue with the steps listed in this lab.

[[lab-8-setup-guide.png]]

- [x] add the percy.io package to your project

In your shell, run:

`npm i --save-dev @percy/storybook`

- [x] add a script to execute percy 

In your `package.json`, add the following line to your scripts:

`"snapshot": "build-storybook && percy-storybook --widths=320,1280"`

- [x] add the config for percy to your config.js

```
-import { configure } from '@storybook/angular';
+import { configure, getStorybook, setAddon } from '@storybook/angular';
+import createPercyAddon from '@percy-io/percy-storybook';
+const { percyAddon, serializeStories } = createPercyAddon();
+setAddon(percyAddon);

// automatically import all files ending in *.stories.ts
const req = require.context('../src', true, /\.stories\.ts$/);
function loadStories() {
  req.keys().forEach(filename => req(filename));
}

configure(loadStories, module);
+// NOTE: if you're using the Storybook options addon, call serializeStories *BEFORE* the setOptions call
+serializeStories(getStorybook);
```

- [x] add your initial state 

You can either add the `PERCY_TOKEN` to your environment or run the `snapshot` command with the token directly:

`PERCY_TOKEN=YOUR_TOKEN_HERE npm run snapshot`

You should now see the first build processing in your project's dashboard:

[[lab-8-initial-state-builds.png]]

- [x] approve your initial state

Once your first build has finished processing, it should show up as `unreviewed`:

[[lab-8-initial-state-unreviewed.png]]

You can review this state by clicking on it. You should then see all of your components in their initial state, as well as the `Approve all` button. Since we haven't made any changes yet, we can safely approve all components.

[[lab-8-initial-state-approve-all.png]]

- [x] produce and approve a second state

Now, we want to test actual visual regressions. To do so, change the label of your button to anything other than the current label. Then run the `snapshot` command again. 

In your builds, you should now see a second build that is being processed.

[[lab-8-second-build-processing.png]]

After the processing has finished, open the build. You should be presented with your very first visual regression:

[[lab-8-second-build-regression.png]]

You can approve this regression by clicking the `Approve` button to the right. 

That's it! You tested your own Storybook for visual regressions and thus came to the end of this workshop. Congratulations!

_Hint: if you got lost, you can always check out the corresponding branch for the lab. need the solution, you can reset it by typing executing `git reset --hard origin/lab-8`_