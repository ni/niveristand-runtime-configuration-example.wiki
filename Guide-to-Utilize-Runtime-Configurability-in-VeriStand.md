# Guide to Utilize Runtime Configurability in VeriStand
## 1. Creating Custom Device
### 1.1. System explorer GUI / Custom Device Configuration APIs
1. Determine which parts of the configuration hierarchy need to be set up at runtime.
2. Avoid populating these sections or channels during the initial configuration of the Custom Device (CD) in System Explorer. Instead, insert a [RuntimeConfigurableSection](Reconfigure-parts-of-your-custom-device-in-a-running-VeriStand-system-without-the-need-to-undeploy#runtime-configurable-section) at the appropriate location. This will act as a placeholder, allowing the actual content to be added and compiled after the system has been deployed.

### 1.2. Custom Device's RT Driver and Action VI Development
1. Implement the [ActionVIOnRecompile](Reconfigure-parts-of-your-custom-device-in-a-running-VeriStand-system-without-the-need-to-undeploy#action-vi-on-recompile) and register it with VeriStand.
    - This callback VI will be responsible for compiling the sections or channels added at runtime after system deployment. It should then pass the compiled data to the RT Driver VI.
2. In the RT Driver VI, implement logic to receive and process the compiled data during runtime. Use a [command loop](Reconfigure-parts-of-your-custom-device-in-a-running-VeriStand-system-without-the-need-to-undeploy#command-loop) to handle incoming information and update subsequent iterations accordingly.
3. When a new configuration is applied, the Veristand channel values should be updated accordingly to ensure that, in the next iteration, Veristand's PCL does not overwrite the values associated with the previous configuration.
4. Send the values corresponding to the channels defined in the newly applied configuration as a response to the message sent by ActionVIOnRecompile.

Refer [Custom Device Example](About-Custom-Device-Example) for a reference implementation.

## 2. Using the Custom Device in Veristand and utilizing Runtime Configurability
### 2.1 Static Configuration of SDF
1. Add the Custom Device (CD) to the System Definition File (SDF) and configure its static parameters.
2. Set up the [RuntimeConfigurableSection](Reconfigure-parts-of-your-custom-device-in-a-running-VeriStand-system-without-the-need-to-undeploy#runtime-configurable-section)(s) based on the number of channels you need to access simultaneously for the specific test set.

### 2.2. Reconfiguration after deploying System definition
1. Write the sections, channels, and their corresponding aliases required for your test into a [Runtime Configuration file](Reconfigure-parts-of-your-custom-device-in-a-running-VeriStand-system-without-the-need-to-undeploy#runtime-configuration-file).
    - Custom Device developers are recommended to provide APIs to help generate the content for this file.
2. After the system is deployed, use the [IRuntimeConfigurationManager](Reconfigure-parts-of-your-custom-device-in-a-running-VeriStand-system-without-the-need-to-undeploy#runtime-configuration-manager-interface) API to attach this configuration to the appropriate RuntimeConfigurableSection.
3. The channels defined in the configuration file will then be accessible through RT Sequences, Set/Get APIs of `IWorkspace2`, and can also be faulted using the `IChannelFault` interface.
4. To switch to a new set of channels for a different test scenario, call the [IRuntimeConfigurationManager](Reconfigure-parts-of-your-custom-device-in-a-running-VeriStand-system-without-the-need-to-undeploy#runtime-configuration-manager-interface) API again with a new configuration file.

## Diagram to Illustrate the Apply Configuration Workflow
![](Resources/Apply%20Runtime%20Configuration%20-%20Flow.png)

## Key Considerations
- **Clear faults before reapplying configuration:** Always clear any faults on runtime configurable channels before reapplying the configuration on the same node. Otherwise, the new configuration may also be faulted.
- **Reapply configuration after host-target disconnection:** If the host disconnects from the target, any runtime configuration applied earlier will be lost. Users must reapply the configuration to continue using channels added at runtime.

**Parent topic:** [Reconfigure parts of your custom device in a running VeriStand system without the need to undeploy](Reconfigure-parts-of-your-custom-device-in-a-running-VeriStand-system-without-the-need-to-undeploy)
