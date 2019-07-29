We are now ready to create our first component. Let’s start with an easy one, a button component.

# Lab

- [x] On your console, run:

```sh
ng generate module button
ng generate component button/button
```

Hint: You can also use the shorthand commands `g` for `generate`, `m` for `module` and `c` for `component`. We will use them from the next sample, onwards.

(TODO: Story erzeugen oder Schematic einfügen.)

- [x] In your IDE, open the file `src/app/button/button.component.ts` and add the following input:

```diff
- import { Component, OnInit } from '@angular/core';
+ import { Component, Input, OnInit } from '@angular/core';

@Component({
  selector: 'app-button',
  templateUrl: './button.component.html',
  styleUrls: ['./button.component.scss']
})
export class ButtonComponent implements OnInit {
+  @Input() label: string;

  constructor() { }

  ngOnInit() {
  }

}
```

- [x] In your IDE, open/create [TODO] the file `src/app/button/button.stories.ts`.

```ts
import {storiesOf} from '@storybook/angular';
import {ButtonComponent} from './button.component';

storiesOf('Forms | Button', module)
  .add('Default', () => ({
    component: ButtonComponent,
    props: {
      label: 'Submit'
    }
  }));
```

# Self-check
