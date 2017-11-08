`T` 应至少标注在 `function`  `class` 上，与内容/参数 相互约束
```
interface MobileSelectStatic{
   new<T> (config: Config<T>): MobileSelect;
}

interface Config<T>{
  triggerDisplayData?: boolean, 
  wheels: WheelData<T>[],
  keyMap?: T,
  callback?: (indexArr: number[], data: T[]) => void,
}
```
此例子， 当`wheels` `T`类型为`string`  `new`类型相应显示为`string`
