Next, we are adding Storybook to our Angular project. Storybook automatically detects the view framework and will update the project accordingly.

# Lab

- [x] If you have run the `ng serve` command in the last lab, stop the development service again by pressing <kbd>Ctrl</kbd>+<kbd>C</kbd>.
- [x] Make sure you are in the project folder. Then run:

```sh
npx -p @storybook/cli@5.1.9 sb init --use-npm
```

- [x] After the installation has completed, please open the `.storybook/config.js` file. Remove the `/stories` part from the path in line 4:

```diff
import { configure } from '@storybook/angular';

// automatically import all files ending in *.stories.ts
- const req = require.context('../src/stories', true, /\.stories\.ts$/);
+ const req = require.context('../src', true, /\.stories\.ts$/);
function loadStories() {
  req.keys().forEach(filename => req(filename));
}

configure(loadStories, module);
```

This change allows us to place stories in all subfolders of your Angular project later on, and not only in the `stories` folder.

# Self-check

Next, run the following command:

```sh
npm run storybook
```

Your browser should open automatically and show the Storybook dev environment with some default stories:

[[lab-1-solution.png]]