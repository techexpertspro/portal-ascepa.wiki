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
```

## Exemplo de teste unitário

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { BreakpointService } from '@portal-ascepa/shared-ui';
import { HomeComponent } from './home.component';

describe('HomeComponent', () => {
  let component: HomeComponent;
  let fixture: ComponentFixture<HomeComponent>;
  let BreakpointServiceSpy: BreakpointService;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [HomeComponent],
      providers: [
        {
          provide: BreakpointService,
          useValue: {
            isPortrait: () => true,
            isLandscape: () => true,
            isIphone: () => true,
          },
        },
      ],
    }).compileComponents();
    BreakpointServiceSpy = TestBed.inject(BreakpointService);
    fixture = TestBed.createComponent(HomeComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should display correct orientation and device information', () => {
    jest.spyOn(BreakpointServiceSpy, 'isPortrait').mockReturnValue(true);
    jest.spyOn(BreakpointServiceSpy, 'isLandscape').mockReturnValue(false);
    jest.spyOn(BreakpointServiceSpy, 'isIphone').mockReturnValue(true);

    fixture.detectChanges();

    const titles = Array.from(
      fixture.nativeElement.querySelectorAll('h1'),
    ) as Array<HTMLHeadingElement>;

    expect(titles[0].textContent).toContain('Orientação Retrato: true');
    expect(titles[1].textContent).toContain('Orientação Paisagem: false');
    expect(titles[2].textContent).toContain('Viewport iPhone: true');
  });
});
```