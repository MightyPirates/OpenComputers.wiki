1. From IDEA, open the OpenComputers.ipr created from `./gradlew idea`
1. Open File->Project Structure (or press Shift+Control+Alt+S)
1. In the left pane select Modules
1. Depending on how you imported the project there may be mulitple top level modules. There should only be one. Keep only the one named OpenComputers which has three sub modules named `OpenComputers_api`, `OpenComputers_main`, and `OpenComputers_test`. Right click on the others and choose to delete them.
1. Set separate output paths for `OpenComputers_api` and `OpenComputers_main`. In the middle pane select `OpenComputers_api`, in the right pane select "Paths" and change the "Output path:" from ending in /main to end in /api
1. Set the scope of other minecraft mods in Dependencies "provided". This needs to be done for `OpenComputers_api` as well as `OpenComputers_main`. Select "Dependencies" in the right pane. A large list of dependencies are listed. All, by default due to importing the gradle properties, will default to "Compile". Set all of the following to "Provided"
    - factorization-api.zip
    - ic2classic-api.zip
    - AgriCraft-1.7.10-1.4.0-beta-2.1.7.10-api.jar
    - Gradle: appeng:RotaryCraft:api:V5c
    - Gradle: appeng:appliedenergistics2:dev:rv2-beta-26
    - Gradle: codechicken:EnderStorage:dev:1.7.10-1.4.5.24
    - Gradle: codechicken:WR-CBE:dev:1.7.10-1.4.1.2
    - Gradle: com.bluepowermod:BluePower:deobf:0.2.928
    - Gradle: com.gregoriust.gregtech:gregtech_1.7.10:dev:5.04.06
    - Gradle: igwmod:IGW-Mod-1.7.10:userdev:1.1.3-18
    - Gradle: li.cil.tis3d:TIS-3D:dev:MC1.7.10-1.2.4.70
    - Gradle: mcp.mobius.waila:Waila:dev:1.5.10_1.7.10
    - Gradle: net.industrial-craft:industrialcraft-2:dev:2.2.654-experimental
    - Gradle: net.sengir.forestry:forestry_1.7.10:dev:4.1.0.44
    - Gradle: dev.modwarriors.notenoughkeys:NotEnoughKeys:deobf-dev:1.7.10-2.0.0b4
    - Gradle: qmunity:QmunityLib:deobf:0.1.105
    - Gradle: tmech:TMechworks:deobf:1.7.10-75.0afb56c
    - Gradle: mrtjp:ProjectRed:dev:1.7.10-4.6.2.82
    - Gradle: :buildcraft:dev:7.0.9
    - Gradle: :GalacticraftCoreAll:3.0.7
    - Gradle: :MekanismAll:7.1.2
    - Gradle: :redlogic:59.0.3
    - Gradle: :CoFHLib:[1.7.10]1.0.0RC7-127
    - Gradle: :CoFHCore:[1.7.10]3.0.3B4-302-dev
    - Gradle: :MineFactoryReloaded:[1.7.10]2.8.0RC8-86
    - Gradle: :ComputerCraft:1.73
    - Gradle: :EnderIO:1.7.10-2.2.1.276
    - Gradle: :Railcraft:1.7.10-9.4.0.0
    - Gradle: :BloodMagic:1.3.0a-1
    - Gradle: :ExtraCells:deobf-1.7.10-2.2.73b129
    - Gradle: :ThaumicEnergistics:1.0.0.1-RV2
    - Gradle: api:rf:2
    - Gradle: codechicken:CodeChickenCore:dev:1.7.10-1.0.4.35
    - Gradle: api:mfr:1
    - Gradle: api:railcraft:1
    - Gradle: appeng:mekanism:api:1.7.10-8.0.1.198
    - Gradle: api:ic2:1
    - Gradle: api:betterstorage:1
    - Gradle: api:immibis:1
    - Gradle: api:coloredlightscore:1
    - Gradle: api:craftguide:1
    - Gradle: api:rblocks:1
    - Gradle: api:invtweaks:1
    - Gradle: appeng:Waila:api:1.5.10_1.7.10
    - Gradle: tconstruct:TConstruct:deobf:1.7.10-1.6.0.jenkins528
    - Gradle: codechicken:NotEnoughItems:dev:1.7.10-1.0.4.107
    - Gradle: codechicken:CodeChickenLib:dev:1.7.10-1.1.3.127
    - Gradle: codechicken:ForgeMultipart:dev:1.7.10-1.1.1.324
    - Gradle: mantle:Mantle:deobf:1.7.10-161.45beb09
1. Again, make sure you repeat this process for both `OpenComputers_api` as well as `OpenComputers_main`.
1. Close Project Structure window (press OK), and Select "Minecraft Client" as the run target
1. Build Project (Shift F9)
