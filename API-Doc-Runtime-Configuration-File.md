# Configuring Custom Device channels at runtime without need to undeploy Runtime configuration file
Represents a runtime configuration file, which contains section property and channels that can be applied under `RuntimeConfigurableSection` without having to undeploy the system using APIs from [IRuntimeConfiguarationManager](Runtime-Configuration-Manager).

**Class:** `RuntimeConfiguration`

**Namespace:** `NationalInstruments.VeriStand.SystemDefinitionAPI`

## RuntimeConfiguration Constructor
Initializes a new instance of `RuntimeConfiguration` with the specified configuration

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `name` | The name of the `RuntimeConfiguration`. |
| `description` | The description of the `RuntimeConfiguration`. |
| `creator` | The user account name of the `RuntimeConfiguration` file creator. |
| `version` | The file format version of the `RuntimeConfiguration` file. |
| `filePath` | The path to the `RuntimeConfiguration` file on disk. |

## RuntimeConfiguration Constructor Overload
Initializes a new instance of `RuntimeConfiguration` with the specified file path.

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `nivsruntimeconfigFile` | Specifies the path to the `RuntimeConfiguration` file. |

## AddChildNodes
Adds sections and channels to the `RuntimeConfiguration`.

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `childNodes` | Specifies the child nodes to be added. |
| `error` | Upon return, contains the error. |

**Returns:** true if the child nodes are added successfully.

## GetChildNodes
Gets an array containing the child nodes added to the `RuntimeConfiguration`.

**Returns:** An array of child nodes added to the `RuntimeConfiguration`.

## SetAliases
Set Aliases for the channels in `RuntimeConfiguration`. The `referencedChannels` are relative `RuntimeConfiguration`.
**Note:** The `runtimeAliasFolderName` must be unique across all runtime configurations. If it's not unique, then only the first applied configuration with that name will be added; subsequent ones will be ignored.

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `runtimeAliasFolderName` | The name of the alias folder under which aliases will be added. |
| `referencedChannels` | The referenced channels. |
| `aliasNames` | The alias names. When the configuration is applied, each alias name will be prefixed with `runtimeAliasFolderName`. |
| `error` | Upon return, contains the error that caused the `RuntimeConfiguration` file to fail saving. If no error occurs, this parameter contains an empty string. |

**Returns:** true if the aliases were successfully applied to the runtime alias folder.

## GetAliases
Retrieves all aliases from a specified runtime alias folder in the `RuntimeConfiguration`.

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `runtimeAliasFolderName` | Upon return, Contains the name of the runtime alias folder from which aliases will be retrieved. |
| `referencedChannels` | Upon return, contains the list of channels linked to the aliases in the runtime alias folder. |
| `aliasNames` | Upon return, contains the list of alias names present under the runtime alias folder. |
| `error` | Upon return, contains any error that occurred while retrieving the aliases. If no error occurs, this parameter will indicate no error. |

**Returns:** true if the aliases were successfully retrieved from the runtime alias folder, otherwise <see langword="false"/>

## SaveConfigurationFile
Saves the `RuntimeConfiguration` to the specified file path.

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `error` | Upon return, contains the error that caused the `RuntimeConfiguration` file to fail saving. If no error occurs, this parameter contains an empty string. |

**Returns:** true if the `RuntimeConfiguration` file was saved successfully.

## SaveConfigurationFile Overload
Saves the `RuntimeConfiguration` to the specified file path.

**Parameters:**

| Parameter name | Description |
| -------------- | ----------- |
| `filePath` | The path to save the `RuntimeConfiguration` file on disk. |
| `error` | Upon return, contains the error that caused the `RuntimeConfiguration` file to fail saving. If no error occurs, this parameter contains an empty string. |

**Returns:** true if the `RuntimeConfiguration` file was saved successfully.

## .net Example to create runtime configuration file

The example code generates a runtime configuration file specifically for the attached custom device used in the example. For more details about custom device and how this program's output contributes to its runtime configuration, please refer to the [Custom Device Example](Custom-Device-Example).

For API documentation and a .NET example demonstrating how to apply, reapply, or remove a runtime configuration, please refer to [Runtime Configuration Manager](Runtime-Configuration-Manager)

```CSharp
using NationalInstruments.VeriStand;
using NationalInstruments.VeriStand.SystemDefinitionAPI;
using System;
using System.Collections.Generic;
using System.Linq;

namespace RuntimeConfigurationDemo
{
    class RuntimeConfigurationDemo
    {
        static void CreateRuntimeConfigurationFiles()
        {
            string GUID_CustomDeviceChannel = "03D3BB99-1485-13A6-561D1F898F032919";
            string GUID_CustomDeviceSection = "03D3BCE1-1485-13A6-564AFE146E39BFDF";
            int NumberOfChannels = 5;

            // Create channels to be added to the configuration file
            List<CustomDeviceChannel> InportChannels_Subset = new List<CustomDeviceChannel>();
            List<CustomDeviceChannel> OutportChannels_Subset = new List<CustomDeviceChannel>();

            int signalIDOffset = 0;
            for (int index = 0; index < NumberOfChannels; index++)
            {
                InportChannels_Subset.Add(new CustomDeviceChannel($"Inport{signalIDOffset + index}", GUID_CustomDeviceChannel));
                OutportChannels_Subset.Add(new CustomDeviceChannel($"Outport{signalIDOffset + index}", GUID_CustomDeviceChannel));
            }

            // Set Channel properties
            for (int index = 0; index < NumberOfChannels; index++)
            {
                SetProperties(InportChannels_Subset[index], CDChannel_Type.Input, true, signalIDOffset + index);
                SetProperties(OutportChannels_Subset[index], CDChannel_Type.Output, true, signalIDOffset + index);
            }

            // Create sections and add channels to the sections
            signalIDOffset = 5;
            CustomDeviceSection inport_group1 = new CustomDeviceSection("Inports_Group1", GUID_CustomDeviceSection);
            for (int index = 0; index < NumberOfChannels; index++)
            {
                var channel = inport_group1.AddCustomDeviceChannelIfNotFound($"Inport{signalIDOffset + index}", GUID_CustomDeviceChannel, out bool newItem);
                SetProperties(channel, CDChannel_Type.Input, true, signalIDOffset + index);
            }

            CustomDeviceSection outport_group1 = new CustomDeviceSection("Outports_Group1", GUID_CustomDeviceSection);
            for (int index = 0; index < NumberOfChannels; index++)
            {
                var channel = outport_group1.AddCustomDeviceChannelIfNotFound($"Outport{signalIDOffset + index}", GUID_CustomDeviceChannel, out bool newItem);
                SetProperties(channel, CDChannel_Type.Output, true, signalIDOffset + index);
            }


            signalIDOffset = 10;
            CustomDeviceSection inport_group2 = new CustomDeviceSection("Inports_Group2", GUID_CustomDeviceSection);
            for (int index = 0; index < NumberOfChannels; index++)
            {
                var channel = inport_group2.AddCustomDeviceChannelIfNotFound($"Inport{signalIDOffset + index}", GUID_CustomDeviceChannel, out bool newItem);
                SetProperties(channel, CDChannel_Type.Input, false, signalIDOffset + index);
            }
            CustomDeviceSection outport_group2 = new CustomDeviceSection("Outports_Group2", GUID_CustomDeviceSection);
            for (int index = 0; index < NumberOfChannels; index++)
            {
                var channel = outport_group2.AddCustomDeviceChannelIfNotFound($"Outport{signalIDOffset + index}", GUID_CustomDeviceChannel, out bool newItem);
                SetProperties(channel, CDChannel_Type.Output, false, signalIDOffset + index);
            }


            CustomDeviceSection[] groups = { inport_group1, inport_group2, outport_group1, outport_group2 };

            // Creating Subset
            string ConfigFilePath_Subset = @"Assets/Runtime Configuration - Subset.nivsruntimeconfig";
            var runtimeConfig_Subset = new RuntimeConfiguration("TestRuntimeConfig",
                "Contains a sub set of channel information of Runtime Configuration Demo Custom Device which can be imported at runtime",
                "National Instruments",
                "1.0",
                ConfigFilePath_Subset);

            // Add the channels and subsections to the configuration file
            Error error;
            runtimeConfig_Subset.AddChildNodes(InportChannels_Subset.ToArray(), out error);
            ErrChk(error, "Adding Inport Channels for Subset");
            runtimeConfig_Subset.AddChildNodes(OutportChannels_Subset.ToArray(), out error);
            ErrChk(error, "Adding Outport Channels for Subset");
            runtimeConfig_Subset.AddChildNodes(groups, out error);
            ErrChk(error, "Adding Sections for Subset");

            // Creating aliases for the channels
            string[] AliasesName_Subset = (InportChannels_Subset.Select(c => "Alias_" + c.Name)).ToList().Concat
                ((OutportChannels_Subset.Select(c => "Alias_" + c.Name)).ToList()).ToArray();
            string[] LinkedChannels_Subset = (InportChannels_Subset.Select(c => c.Name)).ToList().Concat
                ((OutportChannels_Subset.Select(c => c.Name)).ToList()).ToArray();

            // Set aliases in the configuration file
            runtimeConfig_Subset.SetAliases("Subset_Aliases", LinkedChannels_Subset, AliasesName_Subset, out error);
            ErrChk(error, "Setting Aliases for Subset");

            // Save the configuration file
            string saveError;
            runtimeConfig_Subset.SaveConfigurationFile(out saveError);
            if (saveError.Length != 0) Console.WriteLine("Error while Saving Configuration File: " + saveError);
            else Console.WriteLine("Successfully created runtime configuration file - Subset");
        }

        #region Utility Methods
        
        static void SetProperties(CustomDeviceChannel channel, CDChannel_Type Type, bool isFaultable, int CustomProperty_SignalID)
        {
            channel.Type = Type;
            channel.Faultable = isFaultable;

            // Set any custom property as required
            channel.SetI32Property("SignalID", CustomProperty_SignalID);
        }

        static void ErrChk(Error err, string title)
        {
            if (err.IsError)
            {
                Console.WriteLine(title + " failed. Error Code: " + (int)err.ErrorCode);
                // Console.Write(err.Message);
            }
            else
            {
                Console.WriteLine(title + " succeeded");
            }
        }

        #endregion

        static void Main(string[] args)
        {
            try
            {
                CreateRuntimeConfigurationFiles();

            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
            }
        }
    }
}

```

**Parent topic:** [Reconfigure parts of your custom device in a running VeriStand system without the need to undeploy](Reconfigure-parts-of-your-custom-device-in-a-running-VeriStand-system-without-the-need-to-undeploy)
