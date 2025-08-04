# Angular 16 與 Jest 整合相關資訊

## 參考專案與文件

- **Online Demo:** [Angular 16 + Jest](https://stackblitz.com/edit/angular-16-jest-preset)
- [Angular 16 CRUD example](https://github.com/bezkoder/angular-16-crud-example) ****
- [整合用套件 jest-preset-angular](https://thymikee.github.io/jest-preset-angular/docs)
  - 注意：v13 已無文件可參考
  - [v18 example](https://github.com/thymikee/jest-preset-angular/tree/main/examples/example-app-v18)

## 相關套件資訊

需注意 Angular v16 與 Jest 的版本相容性問題，以下為安全的版本:

```json
{
  "devDependencies": {
    "jest": "^29.0.0",
    "jest-preset-angular": "^13.1.0",
    "@types/jest": "^29.0.0",
    "jest-environment-jsdom": "^29.0.0"
  }
}
```

## 設定專案

基於 [Angular 16 CRUD example](https://github.com/bezkoder/angular-16-crud-example) 開發。

### 1. 安裝相關套件

```bash
# npm 
npm i -D jest@29 jest-preset-angular@13 @types/jest@29 jest-environment-jsdom@29
# pnpm
pnpm add -D jest@29 jest-preset-angular@13 @types/jest@29 jest-environment-jsdom@29
```

### 2. jest.config.js

新增在專案根目錄

```javascript
module.exports = {
  preset: 'jest-preset-angular',
  setupFilesAfterEnv: ['<rootDir>/setup-jest.ts'],
  testEnvironment: 'jsdom',
  transformIgnorePatterns: [
    'node_modules/(?!(.*\\.mjs$|@angular|@ngrx))'
  ],
  moduleNameMapper: {
    '^src/(.*)$': '<rootDir>/src/$1',
    '^@app/(.*)$': '<rootDir>/src/app/$1',
    '^@/(.*)$': '<rootDir>/src/$1'
  },
  collectCoverageFrom: [
    'src/app/**/*.ts',
    '!src/app/**/*.module.ts',
    '!src/app/**/*.interface.ts',
    '!src/app/**/index.ts'
  ],
  coverageDirectory: 'coverage',
  coverageReporters: ['html', 'text-summary', 'lcov']
};

```

### 3. setup-jest.ts

新增在專案根目錄

```typescript
import 'jest-preset-angular/setup-jest';

// 全域測試設定
Object.defineProperty(window, 'CSS', { value: null });
Object.defineProperty(window, 'getComputedStyle', {
  value: () => {
    return {
      display: 'none',
      appearance: ['-webkit-appearance'],
    };
  },
});
```

### 4. 修改 tsconfig.spec.json

```json
/* To learn more about this file see: https://angular.io/config/tsconfig. */
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "outDir": "./out-tsc/spec",
    "module": "ES2022",
    "types": ["jest", "node"],
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true
  },
  "include": [
    "src/**/*.spec.ts",
    "src/**/*.d.ts"
  ]
}
```

### 5. 更新 package.json scripts

注意原本就有 `test`，可以改為 `ng:test` 保留

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:ci": "jest --ci --coverage --watchAll=false"
  }
}
```

## 測試範例

### 基本元件測試範例

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { MyComponent } from './my-component.component';

describe('MyComponent', () => {
  let component: MyComponent;
  let fixture: ComponentFixture<MyComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [MyComponent]
    }).compileComponents();

    fixture = TestBed.createComponent(MyComponent);
    component = fixture.componentInstance;
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should render title', () => {
    component.title = 'Test Title';
    fixture.detectChanges();
    
    const compiled = fixture.nativeElement;
    expect(compiled.querySelector('h1')?.textContent).toContain('Test Title');
  });
});
```

### Service 測試範例

```typescript
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { DataService } from './data.service';

describe('DataService', () => {
  let service: DataService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [DataService]
    });
    
    service = TestBed.inject(DataService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should fetch data', () => {
    const mockData = [{ id: 1, name: 'Test' }];

    service.getData().subscribe(data => {
      expect(data).toEqual(mockData);
    });

    const req = httpMock.expectOne('/api/data');
    expect(req.request.method).toBe('GET');
    req.flush(mockData);
  });
});
```
