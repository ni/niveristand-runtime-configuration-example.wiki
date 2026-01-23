# Runtime Configuration Manager Interface
Interface to manage configurations that can be modified at runtime without the need to undeploy.

**Class:** `IRuntimeConfigurationManager`

**Namespace:** `NationalInstruments.VeriStand.ClientAPI`

## ApplyConfigurationToCustomDevice
Applies the configuration from the `configurationFilePath` to the runtime configurable section specified by `runtimeConfigurableSectionPath`.

**Note:** This method removes any previously applied configuration from the specified section before applying the new one.

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `runtimeConfigurableSectionPath` | Path to the Custom Device's runtime configurable section |
| `configurationFilePath` | Path to the file containing the runtime configuration |
| `timeout` | Time in milliseconds to wait for the operation to complete before returning an error. |

**Returns:**  Returns an `Error` object. If no error occurs, the Code property of the Error object is 0.

## RemoveConfigurationFromCustomDevice
Removes the configurations from the specified section.

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `runtimeConfigurableSectionPath` | Path to the Custom Device's runtime configurable section |
| `timeout` | Time in milliseconds to wait for the operation to complete before returning an error. |


## GetActiveConfigurationList
Gets the list of all Runtime Configurations.

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `runtimeConfigurableSectionPaths` | The list of all custom device's runtime configurable section paths. |
| `configurationFilePaths` | The list of all runtime configuration file paths. |
| `configurationFileMD5Checksums` | The list of all MD5s of the `configurationFilePaths`. |

**Returns:**  Returns an `Error` object. If no error occurs, the Code property of the Error object is 0.

## GetActiveConfiguration
Gets the list of all Runtime Configurations.

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `runtimeConfigurableSectionPath` | Path to the Custom Device's runtime configurable section. |
| `configurationFilePath` | Path to the file containing the runtime configuration applied on `runtimeConfigurableSectionPath`. |
| `configurationFileMD5Checksum` | MD5 of the `configurationFilePath` |

**Returns:**  Returns an `Error` object. If no error occurs, the Code property of the Error object is 0.

## RegisterForRuntimeConfigurationChange
Registers an event handler that will be invoked when a change is applied to a particular RuntimeConfigurableSection by the ApplyConfigurationToCustomDevice or RemoveConfigurationFromCustomDevice APIs

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `runtimeConfigurableSectionPath` | Path to the Custom Device's runtime configurable section. |
| `runtimeConfigurationChangeEvent` | Event handler to be called when the event is raised. |

**Returns:**  Error indicating whether registration was successful (e.g. if the runtime configurable section was valid)

## UnregisterForRuntimeConfigurationChange
UnRegisters an event handler that will be invoked when a change is applied to a particular RuntimeConfigurableSection by the ApplyConfigurationToCustomDevice or RemoveConfigurationFromCustomDevice APIs

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `runtimeConfigurableSectionPath` | Path to the Custom Device's runtime configurable section. |
| `runtimeConfigurationChangeEvent` | Event handler to be called when the event is raised. |

**Returns:**  Error indicating whether unregistration was successful (e.g. if the runtime configurable section was valid)

## Example
Please refer to the [example .NET project](https://github.com/ni/niveristand-runtime-configuration-example/tree/main/Examples/RuntimeConfigurationExecutionAPIExample) that demonstrates the usage of the runtime configuration APIs corresponding to the [Runtime Configuration Support Example](https://github.com/ni/niveristand-runtime-configuration-example).

The System Definition File and Runtime Configuration Files used in the example can be found in [Assets](https://github.com/ni/niveristand-runtime-configuration-example/tree/main/Examples/Assets) folder. The instance of [Custom Device Example](Custom-Device-Example) is already inserted and configured in the [RuntimeConfiguationDemo.nivssdf](https://github.com/ni/niveristand-runtime-configuration-example/blob/main/Examples/Assets/RuntimeConfiguationDemo.nivssdf).

**Parent topic:** [Reconfigure parts of your custom device in a running VeriStand system without the need to undeploy](Reconfigure-parts-of-your-custom-device-in-a-running-VeriStand-system-without-the-need-to-undeploy)
