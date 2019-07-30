Now that we've seen basic components, styling, and knobs, we are ready to get in the weeds of Storybook. In this lab, we will create a container component that uses `<ng-content>` to project content. The component we will be creating is a form group, whose sole purpose is to layout it's contents.

## Labs

- [x] generate a new component with the Angular CLI:

```sh
ng g @ngx-storybook/schematics:c form-group
```

This will create a new module for our component and all the scaffolding, just like before.

- [x] add input bindings in `form-group.component.ts`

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

Also, we will need a way to build the correct string for the CSS grid columns in our HTML template from a numerical input value. For this, the code above needs to be extended to include the following lines:

```diff
export class FormGroupComponent {
+  private columnAmount = 2;

  @Input() heading: string;

+  @Input()
+  public set columns(columns: number) {
+    this.columnAmount = columns;
+  }

+  public get columnsTemplate(): string {
+    return `repeat(${this.columnAmount}, 1fr)`;
+  }
}
```

- [x] use input bindings in `form-group.component.html`

```html
<legend>{{ heading }}</legend>
<div class="form-group" [ngStyle]="{'grid-template-columns': columnsTemplate}">
  <ng-content></ng-content>
</div>
```

- [x] create a container component in `form-group.stories.ts`

```ts
@Component({
  selector: 'app-form-group-container',
})
class FormGroupContainerComponent {}
```

- [x] add a template for the container component to host actual component
```diff
@Component({
  selector: 'app-form-group-container',
+  template: `
+    <app-form-group [columns]="columns" [heading]="heading">
+        <app-input [label]="'Username'"></app-input>
+        <app-input [label]="'Password'" [type]="'password'"></app-input>
+    </app-form-group>
+  `
})
class FormGroupContainerComponent {}
```

- [x] add decorator for module metadata 

First, import the `moduleMetadata` decorator in your stories file:

```diff
-import {storiesOf} from '@storybook/angular';
+import {moduleMetadata, storiesOf} from '@storybook/angular';
```

```diff
storiesOf('Components | FormGroup', module)
+  .addDecorator(moduleMetadata({
+    imports: [FormGroupModule, InputModule]
+  }))
   .add('Default', () => ({
    component: FormGroupContainerComponent
   }));
```

The container component should now display the form group in Storybook.

- [x] add props and knobs to the story

First, import the necessary functions for knobs, like in Lab 4:

```ts
import {withKnobs, number, text} from '@storybook/addon-knobs';
```

```diff
storiesOf('Components | FormGroup', module)
  .addDecorator(moduleMetadata({
    imports: [FormGroupModule, InputModule]
  }))
+  .addDecorator(withKnobs)
  .add('Default', () => ({
    component: FormGroupContainerComponent,
+    props: {
+      columns: number('Columns', 1),
+      heading: text('Heading', 'Form Group'),
+    }
  }));
```

- [x] add styles for the heading

At last, the styles for the heading need to be added. Just like before, we will take those styles from Figma and alter them ever so slightly. Here's the code from Figma, that needs to go into `legend`-selector in `form-group.component.scss`:

```css
font-family: SF Pro Display;
font-style: normal;
font-weight: 600;
font-size: 18px;
line-height: 21px;

color: #000000;
```

To create some whitespace, a `margin-bottom` of `24px` is added, and the `font-family` is changed to reflect all OS's:

```css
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

## Self-check

- [x] the `FormGroupComponent` should be visible and the knobs `Columns` and `Heading` should be accessible.