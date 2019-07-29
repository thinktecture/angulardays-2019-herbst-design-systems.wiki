Next, we are adding Storybook to our Angular project. Storybook automatically detects the view framework and will update the project accordingly.

# Lab

If you have run the `ng serve` command in the last lab, stop the development service again by pressing <kbd>Ctrl</kbd>+<kbd>C</kbd>. Make sure you are in the project folder. Then run:

```sh
npx -p @storybook/cli@5.1.9 sb init --use-npm
```

# Self-check

After the installation has completed, run the following command:

```sh
npm run storybook
```

Your browser should open automatically and show the Storybook dev environment:

[[lab-1-solution.png]]