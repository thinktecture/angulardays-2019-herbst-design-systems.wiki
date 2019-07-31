_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you have already checked the branch out, you can reset it by typing executing `git reset --hard origin/lab-5`_

Next, let’s gain some more practical experience in dealing with components, stories, and knobs.

## Lab

- [x] Run the following command.

```sh
ng g @ngx-storybook/schematics:c input
```

- [x] Add three `@Input()` properties to the `InputComponent` class (`src/app/input/input.component.ts`)
  - `label` of type `string`
  - `placeholder` of type `string`
  - `type` of type `'text' | 'password' | 'email'`

- [x] Add a label (`<label>`) and input field (`<input>`) to the HTML template of the `InputComponent` (`src/app/input/input.component.html`).
  - Bind the content of the `label` element to the `label` input property.
  - Bind the `type` attribute of the `input` element to the `type` input property.
  - Bind the `placeholder` attribute of the `placeholder` element to the `placeholder` input property.



- [x] Copy the following styles and paste them into `src/app/input/input.component.scss`.

```scss
:host {
  display: flex;
  flex-direction: column;
  font-family: "SF Pro Display", Helvetica, Arial, sans-serif;
  font-size: 13px;
  line-height: 16px;
}

label {
  font-weight: 600;
  color: #041C31;
  margin-bottom: 8px;
}

input {
  border: 1px solid #E4E8F3;
  box-sizing: border-box;
  border-radius: 10px;
  padding: 12px;
  outline: none;
}

::placeholder {
  color: #9BA1B4;
  opacity: 1;
}
```

- [x] In the stories file (`src/input/input.stories.ts`)…
  - add a `text` knob for `title` and define a default value
  - add a `text` knob for `placeholder` and define a default value
  - add a `select` knob for `type`, add options for `text`, `email` and `password` and pick a default value

> You may refer to the documentation of the [text](https://www.npmjs.com/package/@storybook/addon-knobs#text) and [select](https://www.npmjs.com/package/@storybook/addon-knobs#select) knob types if you like.

## Self-check

<details>
<summary>Solution for TypeScript</summary>
<div>

`src/app/input/input.component.ts`

```html
<label>{{ label }}</label>
<input [type]="type" [placeholder]="placeholder">
```

</div>
</details>

<details>
<summary>Solution for HTML</summary>
<div>

`src/app/input/input.component.html` 

```html
<label>{{ label }}</label>
<input [type]="type" [placeholder]="placeholder">
```

</div>
</details>

<details>
<summary>Solution for Story</summary>
<div>

`src/app/input/input.stories.ts` 

```ts
import {withKnobs, text, select} from '@storybook/addon-knobs';
import {storiesOf} from '@storybook/angular';
import {InputComponent} from './input.component';

storiesOf('Components | Input', module)
  .addDecorator(withKnobs)
  .add('Default', () => ({
    component: InputComponent,
    props: {
      label: text('Label', 'My Label'),
      placeholder: text('Placeholder', 'My Placeholder'),
      type: select('Type', ['text', 'password'], 'text')
    }
  }));
```

</div>
</details>

_Hint: if you got lost, you can always check out the corresponding branch for the lab. need the solution, you can reset it by typing executing `git reset --hard origin/lab-5`_