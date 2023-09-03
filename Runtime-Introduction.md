The following functions are provided to the outside, with usage examples in the [https://github.com/shpz/InputSystem/tree/master/Example](Example Project).

``` typescript
/**
 * Input system interface
 */
export interface IInputSystem {
    /**
     * Get key information
     *
     * @param keyCode 
     * @returns 
     */
    getCodePressed(keyCode: EInputCode): boolean;

    /**
     * Bind axis input
     *
     * @param mappingName Mapping name
     */
    bindAxis(mappingName: MappingName, func: Func1P<number, void>, target?: any): void;

    /**
     * Bind action input
     *
     * @param mappingName Mapping name
     * @param func Task
     * @param target Execution target
     */
    bindAction(mappingName: MappingName, func: Func<void>, target?: any): void;
}

```