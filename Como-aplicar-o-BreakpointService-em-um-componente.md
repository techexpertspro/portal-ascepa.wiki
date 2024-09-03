# Utilizando o BreakpointService no Componente Angular

Este guia mostra como injetar e utilizar o `BreakpointService` no seu componente Angular para adaptar o layout da aplicação com base na orientação e/ou no tamanho da tela.

## Exemplo de Implementação

No exemplo abaixo, o `BreakpointService` é injetado e utilizado em um componente standalone chamado `HomeComponent`:

```typescript
import { CommonModule } from '@angular/common';
import { Component, inject } from '@angular/core';
import { BreakpointService } from '@portal-ascepa/shared-ui';

@Component({
  selector: 'lib-home',
  standalone: true,
  imports: [CommonModule],
  template: `
    <h1>Orientação Retrato: {{ breakpointObserver.isPortrait() }}</h1>
    <h1>Orientação Paisagem: {{ breakpointObserver.isLandscape() }}</h1>
    <h1>Viewport iPhone: {{ breakpointObserver.isIphone() }}</h1>
  `,
  styleUrls: ['./home.component.scss'],
})
export class HomeComponent {
  protected readonly breakpointObserver = inject(BreakpointService);
}