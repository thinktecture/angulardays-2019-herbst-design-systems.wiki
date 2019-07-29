Now that we have created our first component, we want to make it accessible for non-developers, as well. This is where the Storybook addon `knobs` comes into play.

## Labs

- [x] In your IDE, open the file `src/app/button/button.stories.ts` and add the following `imports` as well as the `withKnobs` decorator:

```diff
import {storiesOf} from '@storybook/angular';
import {ButtonComponent} from './button.component';
+import {withKnobs, text} from '@storybook/addon-knobs';

storiesOf('Forms | Button', module)
+  .addDecorator(withKnobs)
  .add('Default', () => ({
    component: ButtonComponent,
    props: {
      label: 'Submit'
    }
  }));
```

Now the story is set up to use knobs. In order to use a knob for the `label` property, change the following line of code:


```diff
import {storiesOf} from '@storybook/angular';
import {ButtonComponent} from './button.component';
import {withKnobs, text} from '@storybook/addon-knobs';

storiesOf('Forms | Button', module)
  .addDecorator(withKnobs)
  .add('Default', () => ({
    component: ButtonComponent,
    props: {
-     label: 'Submit'
+     label: text('Label', 'Submit')
    }
  }));
```

## Self-Check

- [x] in Storybook, you should now be able access the `Knobs`-Tab in the addon panel. If the addon panel does not show up for you, press <kbd>A</kbd> while inside Storybook.

- *TODO*: Screenshot