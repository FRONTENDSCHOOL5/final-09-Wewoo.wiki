```
eslint
{
  "plugins": ["react", "react-hooks", "prettier"],
  "extends": [
    "eslint:recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "prettier"
  ],
  "parserOptions": {
    "ecmaVersion": 2021,
    "sourceType": "module",
    "ecmaFeatures": {
      "jsx": true
    }
  },
  "rules": {
    // 들여쓰기를 2 칸으로 설정
    "indent": ["error", 2],
    // var 키워드를 금지
    "no-var": "error",
    // async 함수에서 항상 await를 사용
    "require-await": "error",
    // ==와 != 연산자 대신 ===와 !== 연산자를 사용
    "eqeqeq": "warn",
    // React 컴포넌트의 prop 타입 체크를 무시
    "react/prop-types": 0,
    // 사용되지 않은 변수에 대한 경고 끄기
    "no-unused-vars": "off",
    // 카멜 케이스 명명 규칙 강제
    "camelcase": "error",
    // 문장 끝에 세미콜론을 사용하도록 설정
    "semi": ["error", "always"],
    // 추가적인 세미콜론 사용을 금지
    "no-extra-semi": "error"
  }
}
```