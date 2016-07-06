Properties that will be ignored by the time machine. Supports nested keys including `@each`
and `*`

```javascript
const ignoredProperties = ['someProp', 'obj.array.@each.somProp', 'obj.array.@each.*.aProp'];

const objectMachine = TimeMachine.Object.create({ content, ignoredProperties });

const arrayMachine = TimeMachine.Array.create({ content, ignoredProperties });
```