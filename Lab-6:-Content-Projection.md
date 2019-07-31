_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you have already checked the branch out, you can reset it by typing executing `git reset --hard origin/lab-6`_

Now that we've seen basic components, styling, and knobs, we are ready to use some more advanced techniques with Storybook. In this lab, we will create a container component that uses the `<ng-content>` element to project content. The component we will be creating is a form group, whose sole purpose is to layout it's contents.

## Labs

- [x] generate a new component with the Angular CLI:

```sh
ng g @ngx-storybook/schematics:c form-group
```

This will create a new module complete with a component and all the scaffolding.

- [x] add a heading to the form group

We now add input properties to our newly created component. First, add a property for `heading` in `src/app/form-group/form-group.component.ts`:

```diff
import {Component, Input, OnInit} from '@angular/core';

@Component({
  selector: 'app-form-group',
  templateUrl: './form-group.component.html',
  styleUrls: ['./form-group.component.css']
})
export class FormGroupComponent implements OnInit {
+  @Input() heading: string;

  constructor() { }

  ngOnInit() {
  }

}
```

This change also needs to be reflected in the template of the component. So let’s head over to `src/app/form-group/form-group.component.html` and add a `legend` element with the `heading` property, right at the top of the template:

```html
<legend>{{ heading }}</legend>
```

In order to see if our change works, we are going to add a test for this property, as well. In the file `src/app/form-group/form-group.stories.ts` add the following lines:

```diff
storiesOf('Components | FormGroup', module)
  .add('Default', () => ({
    component: FormGroupComponent,
+    props: {
+      heading: 'This is a heading'
+    }
  }));

```

In Storybook, you should now see an unstyled legend-element with the test binding.

[[lab-6-legend.png]]

- [x] add a grid container for the projected content

To layout the projected content, we will add a container element to our component, which creates a CSS grid. Let’s start with the input properties for the component. The component should accept a numerical `columns` value and provide a string representing the correct value for the `grid-template-columns` property.
First of all, let’s add an input binding for the `columns` value in `src/app/form-group/form-group.component.ts`:

```ts
  @Input() columns = 2;
```

Then, implement a method to parse a grid columns template from this value. We want the specified amount of columns to take up an equally divided amount of space. The `fr`—or fraction-unit—provides a simple and elegant way to solve this problem:

```ts
  public get columnsTemplate(): string {
    return `repeat(${this.columns}, 1fr)`;
  }
```

Now, we will want to reflect this new feature in the template. So let’s add a bit of HTML to the component’s template in `src/app/form-group/form-group.component.html`:

```html
<div class="form-group" [ngStyle]="{'grid-template-columns': columnsTemplate}">
  <ng-content></ng-content>
</div>
```

This bit of code adds a container for our projected content and at the same time adds a style, rendering our grid columns. However, we can't see the changes in Storybook, just yet. Because we provide Storybook with a specific component, projecting content to that same component isn’t possible in the same story. However, we're able to solve this problem by using a template.

- [x] build a container template in your story

The container template should contain the form group and some projected content. Let's open the `src/app/form-group/form-group.stories.ts` file, remove the `component` assignment and add the template to the story accordingly.

_Hint: As we use other components in the template, we need to import their respective modules first._

```diff
storiesOf('Components | FormGroup', module)
+  .addDecorator(moduleMetadata({
+    imports: [FormGroupModule, InputModule]
+  }))
  .add('Default', () => ({
-    component: FormGroupComponent,
+    template: `
+      <app-form-group [columns]="columns" [heading]="heading">
+        <app-input label="Username"></app-input>
+        <app-input label="Password" type="password"></app-input>
+      </app-form-group>
+    `,
    props: {
      heading: 'This is the heading'
    }
  }));
```

Under the hood, this will render an Angular component containing the form group, which, in turn, contains two input components. Also, there are two input bindings that need to be handed over from the container to the actual component.

Lastly, we are going to use knobs to make the `heading` and `columns` values accessible.

_Hint: Don't forget the decorators for knobs._

```diff
storiesOf('Components | FormGroup', module)
+  .addDecorator(withKnobs)
  .add('Default', () => ({
    template: `
      <app-form-group [columns]="columns" [heading]="heading">
        <app-input [label]="'Username'"></app-input>
        <app-input [label]="'Password'" [type]="'password'"></app-input>
      </app-form-group>
    `,
    props: {
-      heading: 'This is the heading',
+      heading: text('Heading', 'This is the heading'),
+      columns: number('Columns', 2)
    }
  }));
```

In Storybook, you should now see the form group, complete with a heading and two inputs. 

[[lab-6-form-group-complete-no-styling.png]]

- [x] add styles for the heading

At last, the styles for the heading need to be added. Just like before, we will take those styles from Figma and alter them ever so slightly. Here's the code from Figma, that needs to go into `legend` selector in `src/app/form-group/form-group.component.scss`:

```scss
font-family: SF Pro Display;
font-style: normal;
font-weight: 600;
font-size: 18px;
line-height: 21px;

color: #000000;
```

To create some whitespace, a `margin-bottom` of `24px` is added, and the `font-family` is changed to reflect all OS’s:

```diff
legend {
-  font-family: SF Pro Display;
+  font-family: "SF Pro Display", Helvetica, Arial, sans-serif;
  font-style: normal;
  font-weight: 600;
  font-size: 18px;
  line-height: 21px;

  color: #000000;

+  margin-bottom: 24px;
}
```

For the grid, we will need to write our own styles. Luckily for us, this is pretty straight-forward. Simply tell the `.form-group` that it should be a grid, and specify a value for the row- and column-gap respectively:

```css
.form-group {
  display: grid;
  grid-column-gap: 24px;
  grid-row-gap: 24px;
}
```

In Storybook, you should now see the inputs organized in a grid.

[[lab-6-solution.png]]

## Self-check

- [x] the `FormGroupComponent` should be visible and the knobs `columns` and `heading` should be accessible.
- [x] the amount of columns being rendered should change when the knob value is changed.

_Hint: if you got lost, you can always check out the corresponding branch for the lab. need the solution, you can reset it by typing executing `git reset --hard origin/lab-6`_