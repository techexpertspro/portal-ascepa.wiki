## Media Queries Disponíveis

O `BreakpointService` utiliza as seguintes media queries baseadas no `@angular/cdk/layout`:

- **XSmall**: `(max-width: 599px)` - Para dispositivos muito pequenos, como telefones.
- **Small**: `(min-width: 600px) and (max-width: 959px)` - Para dispositivos pequenos, como telefones e tablets pequenos.
- **Medium**: `(min-width: 960px) and (max-width: 1279px)` - Para dispositivos médios, como tablets.
- **Large**: `(min-width: 1280px) and (max-width: 1919px)` - Para dispositivos grandes, como monitores de computador.
- **XLarge**: `(min-width: 1920px)` - Para monitores muito grandes.
- **Handset**: `(max-width: 599px)` - Para telefones em geral.
- **Tablet**: `(min-width: 600px) and (max-width: 839px)` - Para tablets.
- **Web**: `(min-width: 840px)` - Para desktops e laptops.
- **HandsetPortrait**: `(orientation: portrait) and (max-width: 599px)` - Telefones em orientação retrato.
- **TabletPortrait**: `(orientation: portrait) and (min-width: 600px) and (max-width: 839px)` - Tablets em orientação retrato.
- **WebPortrait**: `(orientation: portrait) and (min-width: 840px)` - Desktops e laptops em orientação retrato.
- **HandsetLandscape**: `(orientation: landscape) and (max-width: 959px)` - Telefones em orientação paisagem.
- **TabletLandscape**: `(orientation: landscape) and (min-width: 960px) and (max-width: 1279px)` - Tablets em orientação paisagem.
- **WebLandscape**: `(orientation: landscape) and (min-width: 1280px)` - Desktops e laptops em orientação paisagem.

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