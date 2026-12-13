---
layout: post
author: Wouter Van Schandevijl
title: "The new Angular template syntax"
subTitle: "Shorter & Sweeter"
date: 2024-12-15
desc: >
  I don't think anyone ever liked the `*ngIf`,
  nor all the typing that came with it.
  <br><br>
  Now it's finally become much shorter, more versatile,
  and with standalone being the new default, also no
  longer needed to be explicitly imported!
bigimg:
  url: angular-template-syntax-big.png
  prompt: "angular template"
  origin: Midjourney
img:
  url: angular-template-syntax.png
  origin: Midjourney
  prompt: "template"
categories: javascript
tags: [tutorial,angular]
extras:
  - url: https://github.com/itenium-be/Angular-Days
    desc: "See src/app/new-template for side-by-side comparison"
package-versions:
  - package: angular
    version: 22
toc:
  title: Template Syntax
  icon: icon-angular
last_modified_at: 2026-12-12
updates:
  - date: 2026-12-12
    desc: "Added template expression syntax up to Angular 22"
socials:
  linkedin: "https://www.linkedin.com/posts/itenium_itenium-keeponlearning-itdevelopment-activity-7275827773707829248-edGh"
  facebook: "https://www.facebook.com/share/p/186FgZJHrW/"
  twitter: "https://x.com/itenium_be/status/1870061737682018670"
---

Compared to other SPA frameworks, Angular really made it quite
cumbersome to do simple things like an if/else to show/hide
certain UI parts.

The new syntax is so much more succinct, it gets rid of excess
html tags, is easier to remember and it doesn't need to be
added to the `imports` array of a standalone component.

<!--more-->

## @if

### Old Syntax

Need to import `NgIf` from `@angular/common`.

```html
<span *ngIf="boolVar; else boolFalse">
  TRUE
</span>
<ng-template #boolFalse>
  FALSE
</ng-template>
```

### New Syntax

```html
@if(boolVar) {
  TRUE
} @else {
  FALSE
}
```


<!--block1-->


## @for

### Old Syntax

Need to import `NgFor` from `@angular/common`. 

```html
<span *ngFor="let el of elements; index as i; first as isFirst">
  {% raw %}{{ i }}: {{ el.desc }} (first={{isFirst}}){% endraw %}
</span>
```

Available "special" variables:
- index & count
- odd & even
- first & last

Adding `trackBy: trackElFn` is optional
and is only needed when you are running into performance issues.

```ts
trackElFn(index: number, el: T) {
  return el.id;
}
```


### New Syntax

The track is mandatory in the new syntax.

```html
@for(el of elements; track el.id; let i = $index; let isFirst = $first) {
  {% raw %}{{ i }}: {{ el.desc }} (first={{isFirst}}){% endraw %}
}
```

## @switch

### Old Syntax

Need to import `NgSwitch`, `NgSwitchCase` and `NgSwitchDefault` from `@angular/common`.

```html
<div [ngSwitch]="aNumber">
  <span *ngSwitchCase="1">ONE</span>
  <span *ngSwitchCase="2">TWO</span>
  <span *ngSwitchDefault>OTHER</span>
</div>
```

### New Syntax

```html
@switch(randomNumber) {
  @case(1) {ONE}
  @case(2) {TWO}
  <!-- NG21.1: support for multiple cases with single block -->
  @case(3)
  @case(4) {THREE-FOUR}
  @default {OTHER}
}

<!-- NG21.2: Compile-time error for unhandled values of union types -->
@switch(status) {
  @case('A') {StatusA}
  @default never;
}
```

## @let

### Old Syntax

This was previously not possible out of the box but the
same could be achieved with an `ngIf`:

```html
<span *ngIf="randomObs$ | async as randomNr">
  Nr = {% raw %}{{ randomNr }}{% endraw %}
</span>
```


### New Syntax

Don't forget the ending `;`!

```html
@let randomNr = randomObs$ | async;
Nr = {% raw %}{{ randomNr }}{% endraw %}
```


## Template Expressions

Not just the blocks, the expressions inside the templates
also keep getting closer to plain TypeScript.

```html
{% raw %}<!-- NG19.2: template literals -->
{{ `hello ${name}` }}

<!-- NG21: regex literals -->
{{ /\d+/.test(code) }}


<!-- NG20.1: assignment operators -->
<button (click)="count += 1; label ??= 'x'">+</button>

<!-- NG22.3: increment/decrement (not in interpolations) -->
<button (click)="count++">+</button>


<!-- NG20: in -->
@if ('admin' in user.roles) { ... }

<!-- NG21.2: instanceof -->
@if (shape instanceof Circle) { ... }


<!-- NG21.1: spread -->
<app-x [cfg]="{...defaults, size: 'lg'}" [ids]="[...ids, 0]" />
{{ format(...args) }}

<!-- NG21.2: Arrow functions with expression body only -->
{{ items.filter(i => i.active).length }}{% endraw %}
```

Angular 22: comments inside an element tag:

```html
<div
  // why this div exists
  /* block comment */
  class="box"
></div>
```

### Tagged Template Literals

From Angular 20.

```ts
{% raw %}@Component({
  template: `<p>{{ t`hello ${name}` }}</p>`,
})
export class GreetingComponent {
  private translations: Record<string, string> = {
    'hello {}': 'hallo {}',
  };

  t(strings: TemplateStringsArray, ...values: string[]): string {
    const key = strings.join('{}');
    const translated = this.translations[key] ?? key;
    return translated.replace('{}', values[0]);
  }
}{% endraw %}
```

### Other

- NG20: exponentiation: `{{ 2 ** 10 }}`
- NG20: `void`: `(click)="void save()"`
- NG22: `?.` returns `undefined` instead of `null`; `ng update` wraps existing usages in `$safeNavigationMigration(...)`

See the [expression syntax docs](https://angular.dev/guide/templates/expression-syntax)
for what's (still) not supported.
