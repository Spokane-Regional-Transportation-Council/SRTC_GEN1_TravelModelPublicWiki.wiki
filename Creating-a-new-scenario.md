The Visum 22 scenario manager allows for flexible scenario creation and adjustment. To create a new scenario, navigate to the 'Scenarios' tab in the scenario manager and click the '+' button in the bottom left. After naming the scenario, there are 3 fields to specify, each of which have a corresponding tab:

### Modifications

Modifications define changes to apply to the scenario. These changes can be physical network changes, like a new or closed roadway or transit line, or attribute adjustments, like changing socioeconomic data or roadway speeds.

To add a Modification:

1. Navigate to the 'Modifications' tab and click the '+' button in the bottom left

![IMG13](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/f9661838-2673-4cf0-baf7-4baf416e624d)

2. Name the new Modification. Click 'OK'
3. Select Dependencies and Exclusions (if applicable)

      * Dependencies are Modifications that must exist for the new Modification to exist. For example, a new transit line running along a new highway is dependent on that highway being built first.

      * Exclusions are Modifications that cannot exist together with the new Modification. Visum will prevent both Modifications from being used in the same scenario. For example, 2 new bridges are being considered but only 1 will eventually be built. 

      * If no Dependencies or Exclusions are required, select 'Base version'. Other scenarios can be selected if their Dependencies and Exclusions all apply to the new Modification.

![IMG14](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/844d6fd6-d746-448b-977e-e34d3c3f3909)

4. Click OK and a new window of Visum will open. The network and attribute values will be set up according to the Dependencies selected for the Modification

5. Make changes to the network and attributes as desired. Save the Modification

Back in the 'Scenarios' tab, Modifications can be added to each scenario one by one by clicking on the three dots in the specific scenarios row, under the 'Modifications' field. 

![IMG15](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/5196a55d-2e41-4da1-91f5-28636c16eae5)

The below window will open, allowing the user to select specific Modifications for the specific scenario. This allows for very fine customization of model scenarios. 

![IMG16](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/9c8b4eb0-bc12-4da6-8d65-7eae246a1d0e)

When Modifications are selected and the scenario is run, Visum will reconcile all selected Modifications into a working network and object attribute tables.

When no Modifications are specified, the model runs with all network objects set to the 'Base' version. 

### Procedure parameter set

This field defines the procedure sequence to be used when running the scenario. New Procedure parameter sets can be added in the corresponding tab in the scenario manager. 

![IMG17](https://github.com/Spokane-Regional-Transportation-Council/SRTC_GEN1_TravelModelPublicWiki/assets/19113826/9deb1750-678e-441c-acd0-c432d2ca2799)

When no Procedure parameter set is specified, the model runs with the Procedure sequence present in the 'Base' version. 

### Global layout

Global layout gives the user the ability to define the layout of tables and other visualizations in the version file. This can be useful for setting up congestion maps and other ways to view model outputs, and not have to recreate the visualization every time the model is run. This field is optional and will not affect the way the model operates when running.

