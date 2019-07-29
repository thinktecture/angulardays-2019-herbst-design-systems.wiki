TODO: Intro Text

## Labs

- [x] In your IDE, open the file `src/app/button/button.component.ts` and add the following `@Input()` property:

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

- [x] TODO: ADD KNOBS TO STORY 

```ts
```

## Self-Check

TODO