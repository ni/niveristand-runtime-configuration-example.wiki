# Enable end users to reconfigure parts of your custom device in a running VeriStand system without the need to undeploy

VeriStand 2025 Q4 introduces a new feature that can be leveraged by custom device developers to enable their end users to leave specific sections in the custom device unconfigured during deployment, and then add sections or channels with desired properties as child nodes under these sections after deployment.
The newly added channels will behave exactly like statically added channels, except for a few [limitations](#limitations).

To support this functionality, a set of new APIs and Custom Device callbacks have been provided. When used in combination, these enable seamless runtime modifications to the SDF.

**For Custom Device developers:**
1. [Runtime Configurable Section](#runtime-configurable-section) - A static section is added to the System Definition File (SDF) that allows its child elements to be reconfigured at runtime.
2. [ActionVIOnRecompile](#action-vi-on-recompile) - Callback responsible for compiling newly added configurations and sending the compiled data to the RT Driver.
3. [Command Loop](#command-loop) - A command loop in the RT Driver to process runtime configuration change requests.

**For End users:**
1. [Runtime Configuration Manager Interface](#runtime-configuration-manager-interface) - Execution API to apply new configurations or import additional channels during runtime.
2. [Runtime Configuration File](#runtime-configuration-file) - System Definition API to create or update configuration files that are applied during runtime.

```txt
To leverage this feature, the Custom Device must be designed to interpret channel configurations at runtime and respond appropriately based on the active configuration.
```

## Use case
This functionality is particularly beneficial for custom device developers working with systems that have a large number of variables where not all channels or signals are used simultaneously. Depending on the test case or scenario, only a subset of the total signals is active at any given time. Rest Bus Simulation applications are a typical example.

With this feature, users can treat the reserved channels as a configurable subset of signals. For each test scenario, the current configuration can be unloaded and replaced with a new one, enabling flexible and efficient signal management without redeploying the system definition.

# Runtime Configurable Section
A new section type has been introduced with the GUID **B3719808-4C47-465D-9F57-EB314FFC301A**. This section allows child nodes such as channels and sub-sections stored inside a [Runtime Configuration File](#runtime-configuration-file) to be dynamically added while the system is deployed using [Runtime Configuration Manager](#runtime-configuration-manager-interface) APIs.

## Section Properties:
- `Reserved Channel Capacity`: Specifies the number of channels that can be added under this section during system deployment.
- `Is Faultable`: Indicates whether the channels within this section support fault injection.
- `Is Scalable`: Indicates whether the channels within this section support scaling.

## Custom Device API Support:
To add a Runtime Configurable Section, use the following API:

`NI VeriStand - Add Custom Device Runtime Configurable Section.vi`

### Configuring Runtime Configurable Section
A default configuration page is provided to manage the properties of this section. If desired, users can define a custom page corresponding to the GUID **B3719808-4C47-465D-9F57-EB314FFC301A** using the Custom Device XML file. Once defined, the newly introduced APIs can be used to access and modify the section's properties.
Available APIs for Property Access and Modification:
- `NI VeriStand - Get Custom Device Runtime Configurable Section Channel Capacity.vi`
- `NI VeriStand - Get Custom Device Runtime Configurable Section Faultability.vi`
- `NI VeriStand - Get Custom Device Runtime Configurable Section Scalability.vi`
- `NI VeriStand - Set Custom Device Runtime Configurable Section Channel Capacity.vi`
- `NI VeriStand - Set Custom Device Runtime Configurable Section Faultability.vi`
- `NI VeriStand - Set Custom Device Runtime Configurable Section Scalability.vi`

# Action VI on Recompile
A new ActionVI named `ActionVIOnRecompile` has been introduced, modeled after `ActionVIOnCompile`. This ActionVI facilitates the compilation of runtime-configurable channel data and triggers an event dispatched to the Command Loop on the RT side.

This ActionVI is invoked with a runtime-configurable section that includes newly added child nodes when the user calls [ApplyConfigurationToCustomDevice](./Runtime%20Configuration%20Manager.md#ApplyConfigurationToCustomDevice), and with no child nodes when the user calls the [RemoveConfigurationFromCustomDevice](./Runtime%20Configuration%20Manager.md#RemoveConfigurationFromCustomDevice) API.

To send configuration data to the RT portion of the custom device, it is recommended to use the existing `Send Message to Custom Device` API. Please note that this is a blocking call, so ensure an appropriate timeout is set.

![Send Command](./Resources/SendCommand.png)

# Command Loop
A command loop that must be implemented in the RT Driver to receive compiled runtime configuration data and execute necessary actions (such as partial or full reconfiguration) to apply the changes.
This loop is similar to the existing implementation in Asynchronous Custom Devices. A similar approach can be applied to the inline variants of Custom Devices as well.

![command loop](./Resources/command%20loop.png)

The data sent by `ActionVIOnRecompile` is received within the command loop. Ensure that the corresponding case to handle this event is implemented. This section is where you can add logic to partially or fully reinitialize the custom device to accommodate runtime configuration changes. It is recommended to send a response only after the custom device is fully prepared to operate on channels affected by the runtime configuration.

# Runtime configuration file
A runtime configuration file contains a subset of the System Definition File (SDF), including channel details, properties, and aliases, that can be imported during execution. A new set of System Definition APIs is provided to help generate these files.

For API documentation and a .NET example on how to create a runtime configuration file, please refer to [Runtime Configuration File](./Runtime%20Configuration%20File.md)

```
These APIs can be leveraged by Custom Device developers to build wrapper interfaces that generate tailored runtime configurations specific to their Custom Device implementations.
```

# Runtime Configuration Manager Interface
A new Execution API to manage configurations that can be modified at runtime without the need to undeploy.

For API documentation and a .NET example demonstrating how to apply, reapply, or remove a runtime configuration, please refer to [Runtime Configuration Manager](./Runtime%20Configuration%20Manager.md)

# Set/Get all the variable state
Although only a subset of variables may be used in specific test scenarios, there can be cases where a large number or even all variables need to be accessed. This might be necessary for tasks such as performing negative testing, where all variables need to be accessed and (re)initialized.

For more details, refer to [Accessing Large Number of Variables](./Accessing%20Large%20Number%20of%20Variables.md).

# Limitations

**Veristand support for runtime configurable channels:**

As of now, channels which are configured at runtime:
- Are usable within real-time sequences.
- Support faulting capabilities.
- Are accessible through .NET APIs
 
**Limitations of runtime-configured channels:**
- Do not support mappings
- Do not support scaling
- Do not support calibration
- Cannot be viewed or edited in the VeriStand UI
- Cannot be applied through remote gateway

# Related reference:
- [Guide to utilize Runtime Configurability in VeriStand](./Guide%20to%20Utilize%20Runtime%20Configurability%20in%20VeriStand.md)
- [About Custom Device Example](./About%20Custom%20Device%20Example.md)
- [Accessing Large Number of Variables](./Accessing%20Large%20Number%20of%20Variables.md)
- [Runtime Configuration Manager Interface](./Runtime%20Configuration%20Manager.md)
- [Runtime Configuration File](./Runtime%20Configuration%20File.md)
