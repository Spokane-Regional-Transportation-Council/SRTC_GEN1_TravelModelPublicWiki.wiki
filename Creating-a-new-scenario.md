The Visum 22 scenario manager allows for flexible scenario creation and adjustment. To create a new scenario, navigate to the 'Scenarios' tab in the scenario manager and click the '+' button in the bottom left. After naming the scenario, there are 3 fields to specify, each of which have a corresponding tab:

### Modifications

Modifications define changes to apply to the scenario. These changes can be physical network changes, like a new or closed roadway or transit line, or attribute adjustments, like changing socioeconomic data or roadway speeds.

To add a Modification:

1. Navigate to the 'Modifications' tab and click the '+' button in the bottom left

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/d5763e72-3afd-4fa0-b2dd-2cdd178ce24b)

2. Name the new Modification. Click 'OK'
3. Select Dependencies and Exclusions (if applicable)

      * Dependencies are Modifications that must exist for the new Modification to exist. For example, a new transit line running along a new highway is dependent on that highway being built first.

      * Exclusions are Modifications that cannot exist together with the new Modification. Visum will prevent both Modifications from being used in the same scenario. For example, 2 new bridges are being considered but only 1 will eventually be built. 

      * If no Dependencies or Exclusions are required, select 'Base version'. Other scenarios can be selected if their Dependencies and Exclusions all apply to the new Modification.

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/e800d0c1-56bd-4c00-b9a2-f627cce75742)

4. Click OK and a new window of Visum will open. The network and attribute values will be set up according to the Dependencies selected for the Modification

5. Make changes to the network and attributes as desired. Save the Modification

Back in the 'Scenarios' tab, Modifications can be added to each scenario one by one by clicking on the three dots in the specific scenarios row, under the 'Modifications' field. 

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/016696c5-43e2-413f-baee-850d981630a1)

The below window will open, allowing the user to select specific Modifications for the specific scenario. This allows for very fine customization of model scenarios. 

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/9a3d6ee5-46cd-4ef8-80df-df08eec73d0b)

When Modifications are selected and the scenario is run, Visum will reconcile all selected Modifications into a working network and object attribute tables.

When no Modifications are specified, the model runs with all network objects set to the 'Base' version. 

### Procedure parameter set

This field defines the procedure sequence to be used when running the scenario. New Procedure parameter sets can be added in the corresponding tab in the scenario manager. 

![image](https://github.com/RSGInc/SRTC_GEN1_TravelModel/assets/58484846/08cd22ea-2b6f-4fef-8307-1744ee27523c)

When no Procedure parameter set is specified, the model runs with the Procedure sequence present in the 'Base' version. 

### Global layout

Global layout gives the user the ability to define the layout of tables and other visualizations in the version file. This can be useful for setting up congestion maps and other ways to view model outputs, and not have to recreate the visualization every time the model is run. This field is optional and will not affect the way the model operates when running.

