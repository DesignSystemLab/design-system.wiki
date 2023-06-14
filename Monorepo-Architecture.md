## Monorepo 구성 방식
![monorepo](https://github.com/DesignSystemLab/design-system/assets/46988995/02e16296-5c76-4275-aeb4-ba81dd2aadaa)
**J Design System**은 모노레포 방식으로 구성되어 있습니다. 이는 여러 개의 독립적인 UI 컴포넌트가 동일한 저장소를 사용한다는 것을 의미합니다. 이 방식을 채택한 이유는 패키지 간에 공통으로 사용하는 코드와 각 컴포넌트 패키지마다 프로젝트 환경을 일관성 있게 유지할 수 있기 때문입니다. 모노레포를 도입하며 디자인 시스템 개발에서, UI 컴포넌트라는 동일한 도메인 개발 아래 의존성 변화를 쉽게 파악할 수 있었고 동일한 DevOps를 사용할 수 있습니다.

### Yarn Workspaces
`yarn workspaces`는 [yarn](https://classic.yarnpkg.com/blog/2017/08/02/introducing-workspaces/)에서 제공해주는 하위 패키지들에 대한 의존성 관리 기능 입니다. 이를 이용해서 모노레포 구조를 구축할 수 있었습니다. `foreach`, `list`등 하위 패키지 접근에 대한 효율적인 명령어도 제공해주고 있습니다.

### Configure
최상위 `package.json`에 아래와 같이 하위 패키지 경로를 설정하고, 편의상 각 패키지들을 별개로 설치할 수 있도록 지원하고자 하기 때문에 private 옵션은 설정하지 않았습니다.
```json
{
    "name": "jdesignlab",
    "packageManager": "yarn@3.3.1",
    "workspaces": [
        "packages/*"
    ]

}
```
최종적으로 아래와 같이 패키지 구조를 구성하였습니다. 각 패키지마다 공통적으로 필요한 `stroybook`, `jest`, `tsconfig` 구성 파일은 최상위에 위치시키고, 하위 컴포넌트에서 확장하여 사용하고 있습니다.
```text
📂JDesignSystem
├── packages
├── storybook-static
├── README.md
├── clean-package.config.json
├── jest.config.ts
├── lerna.json
├── package.json
|     ├── box
|     ├── button
|     ├── card
|     ├── checkbox
|     ├── drawer
|     ├── dropdown
|     ├── flex
|     ├── icons
|     ├── input
|     ├── j-provider
|     ├── modal
|     ├── popover
|     ├── radio
|     ├── react
|     ├── react-utils
|     ├── select
|     ├── stack
|     ├── tabs
|     ├── test
|     ├── text
|     ├── textarea
|     ├── theme
|     ├── tooltip
|     └── utils
├── rollup.config.js
├── setup-jest.ts
├── tsconfig.json
├── tsupconfig.ts
└── yarn.lock
```

### 