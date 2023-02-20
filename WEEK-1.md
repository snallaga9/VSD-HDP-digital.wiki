### github repo
 https://github.com/kunalg123/sky130RTLDesignAndSynthesisWorkshop.git
![https:github com kunalg123 sky130RTLDesignAndSynthesisWorkshop](https://user-images.githubusercontent.com/110479456/219801855-099b8587-d1cf-46ae-98cc-872d0521e88d.png)
* copy the gitrepo url & clone it in the directory
![git clone directory](https://user-images.githubusercontent.com/110479456/219881452-d71ab788-8298-465f-9a2c-bec8a22239d9.png)
* directory structure after cloning
![directory structure](https://user-images.githubusercontent.com/110479456/219881576-61f7508f-7f88-4332-a238-060032c54647.png)

## simulator
### executing steps:
1.  **iverilog design_file.v testbench_design_file.v**

// you can also give **iverilog design_file.v testbench_design_file.v -o design_executable** 

2.  **./a.out**

//this a.out executable file is generated or ./design_executable if you have specified any

3. **testbench_design_file.vcd**

//vcd dump file is generated

4. **gtkwave testbench_design_file.vcd**

//waveform viewer will openup with the input & output stimulus.

* expand 
![Screenshot from 2023-02-18 18-28-05](https://user-images.githubusercontent.com/110479456/219882355-ab1fede3-e02d-4972-a95e-c7c1e9a2368c.png)
* drag & drop the signals
![Screenshot from 2023-02-18 18-30-11](https://user-images.githubusercontent.com/110479456/219882435-c6aab7ad-2fb2-401d-9dd2-9107b3a8fe07.png)
* you can change signals color by right-clicking on the signal and selecting the color options.
![image](https://user-images.githubusercontent.com/110479456/219882462-c5f26380-63e1-4d27-b5ad-e3145d14048c.png)
![image](https://user-images.githubusercontent.com/110479456/219882469-28d9f441-c0f3-472e-ad01-3200916972eb.png)
* to extend the run time simulation, cahnge the $finish dealy from #300 to #500 for example to increase the run time to 500ns
![Screenshot from 2023-02-18 18-33-48](https://user-images.githubusercontent.com/110479456/219882552-5a9f3b9e-5324-4fcd-82e5-58e31cc300d9.png)


## synthesis
### executing steps:
1. **read_liberty -lib $PATH/*.lib** 

// in our case read_liberty -lib ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib

* you are reading the .lib content //all the models

2. **read_verilog design.v**

//reading the design or loading the design

3. **synth -top design_name**

//give design_name for it to be relevant

* read the statistics it prints to see the models it loads for the design.

4. **abc -liberty $PATH/*.lib**

//technology mapping using ABC

5. **show design_name**

//design_name given in the synthesis run step.3 "synth -top design_name"

# Day 1
### Labs:
* iverilog - simulation tool
![Screenshot from 2023-02-18 19-10-59](https://user-images.githubusercontent.com/110479456/219883862-3fb7f2d0-fafc-40a4-b9c0-d348d0ab7df9.png)
![Screenshot from 2023-02-18 19-12-33](https://user-images.githubusercontent.com/110479456/219883921-4957e7c8-58c9-4a7d-a54a-9fd4cea54765.png)


* yosys - synthesis tool
![pg-13](https://user-images.githubusercontent.com/110479456/219799495-bfabdd94-e479-4eff-8e7d-1187bc12c31d.png)

* read the liberty file .lib
* read the verilog design
![read_verilog read_liberty](https://user-images.githubusercontent.com/110479456/219922115-b8d7cbd8-c1a2-45b7-b41b-a964cfa576d6.png)


* now perform the synthesis on the loaded design

![synthesis](https://user-images.githubusercontent.com/110479456/219922202-b3a5fd8e-262c-4815-bba5-7bb5c5b46f96.png)
![statistics and realized good_mux after synthesis](https://user-images.githubusercontent.com/110479456/219922241-f3381e5b-947b-4f3c-bf32-94b2a0b9d8b9.png)
* show design_name given in synthesis run will display realized logic.
![abc technology mapping](https://user-images.githubusercontent.com/110479456/219922291-bdf0888b-4071-4dd8-8270-375f7e7a6fe0.png)
![abc results and technology mapped](https://user-images.githubusercontent.com/110479456/219922340-d7c42d5f-a172-4033-a149-d00c324aa41e.png)

* write the netlist file after running abc technology mapping

![writing netlist after abc technology mapping](https://user-images.githubusercontent.com/110479456/219922966-a95da22e-cd1b-4559-b9eb-cf94464fbf12.png)

* this is how the netlist file looks without technology mapping

![writing netlist before technology mapping](https://user-images.githubusercontent.com/110479456/219922996-81e468a7-8cc8-4002-83c4-65caa00228c0.png)

* write_verilog -noattr design_netlist.v // -no_attr switch enabled

![writing netlist with -noattr switch](https://user-images.githubusercontent.com/110479456/219923061-2b371b71-daa0-4017-a2ab-20f4d69e3fa9.png)

![Screenshot from 2023-02-19 04-57-08](https://user-images.githubusercontent.com/110479456/219923113-8d717f4a-f1e7-420c-a0e3-315476a611da.png)


**executing different way:**

![order of execution](https://user-images.githubusercontent.com/110479456/219923228-4d79da31-538b-42a6-856f-84f7c9732de5.png)

* without reading liberty file here I have read_verilog deisgn and performed synthesis, which doesn't matter for synthesis

![no read library synth execution](https://user-images.githubusercontent.com/110479456/219923286-16f03479-ba50-48b2-b96d-f038bf9d2a31.png)
* statistics 

![print statistics](https://user-images.githubusercontent.com/110479456/219923375-fc4a36e9-998c-4294-84e7-952e0e15514e.png)



* but it is necessary to read_liberty file before performing technology mapping, otherwise the tool realization is not correct. Tool gets confused to map.

![abc mapping without reading liberty file](https://user-images.githubusercontent.com/110479456/219923329-f8070bf3-845e-4c36-ab37-f1f54954f462.png)

* read liberty file before technology mapping using abc tool and the realization looks:
   
![abc results and technology mapped after reading liberty file](https://user-images.githubusercontent.com/110479456/219923441-8d99f14e-f651-434c-828c-3405975dc6a5.png)
 




## Day 2
* Do not edit this file
![library file  lib file](https://user-images.githubusercontent.com/110479456/219803806-1fec20d9-259d-4d2b-b685-d40ea718e4f7.png)

### execute this if you have D-Flip FLop synthesized during synthesis
![pg-26 dff yosys lib](https://user-images.githubusercontent.com/110479456/219800184-81b7aaf9-accf-424a-8077-de3f01f90e0b.png)

### Hierarchical design
![hier flat](https://user-images.githubusercontent.com/110479456/219805637-32870666-2bc5-4f13-aa40-260a9c260154.png)
![a out multiple modules v](https://user-images.githubusercontent.com/110479456/219806558-fb4c57c8-1a38-41f2-bbe6-9493b25c4c16.png)
![color ](https://user-images.githubusercontent.com/110479456/219808993-f07fba83-0dde-4fc7-842c-170c78e2d96c.png)
![synth](https://user-images.githubusercontent.com/110479456/219811227-dc3aa8b5-cd33-469c-830b-a2db666dd365.png)
![Screenshot from 2023-02-17 22-43-45](https://user-images.githubusercontent.com/110479456/219811498-bd34566d-765e-430a-b200-2406825c2422.png)
![abc linking design to library](https://user-images.githubusercontent.com/110479456/219811686-a4f053d4-483e-47ab-a557-591ceadc29f0.png)
![show multiple modules](https://user-images.githubusercontent.com/110479456/219812138-3dfc5a60-2adb-4104-8f03-a3af5017ac22.png)
![write_verilog hierarchical](https://user-images.githubusercontent.com/110479456/219812524-ef34f3b0-27ab-41ab-af2a-f36bf49a1a49.png)
![image](https://user-images.githubusercontent.com/110479456/219812771-142a86b5-2545-43db-b090-3590c3c028dc.png)

### Flattening the hierarchy
![flattened](https://user-images.githubusercontent.com/110479456/219813000-1d6f377a-a684-448f-9cb1-747a6493b5dc.png)
![Screenshot from 2023-02-17 22-57-41](https://user-images.githubusercontent.com/110479456/219812911-fbf20618-2888-4e21-adad-38550896003c.png)
![show after flattening](https://user-images.githubusercontent.com/110479456/219813231-fa5ad274-f699-430f-8107-cc9607ba8cab.png)
![synth hier](https://user-images.githubusercontent.com/110479456/219814008-ed089127-aa35-44aa-b2bc-d0f38072ea68.png)

* you can notice in the statistics that submodule1 is AND gate logic & submodule2 is OR gate logic


### syntheisizing the submodules:
![synth submodule 1](https://user-images.githubusercontent.com/110479456/219814098-7a92a660-29de-45cc-b015-abc879f521e8.png)
![show submodule1](https://user-images.githubusercontent.com/110479456/219814314-2eca38b9-3001-4fcf-b2e2-c43da9a13265.png)
![synth submodule2](https://user-images.githubusercontent.com/110479456/219814474-7d778553-5419-4831-a3a1-d0ce7b88322c.png)
![show submodule2](https://user-images.githubusercontent.com/110479456/219814534-1257ef9e-90ef-4a8e-8542-f79b9a9e2baa.png)

### DFF
![DFF verilog files](https://user-images.githubusercontent.com/110479456/219814777-d1acf881-78fe-44e4-8a20-540f4989693b.png)
![synth dff_syncres](https://user-images.githubusercontent.com/110479456/219815131-2139459a-f69f-49cb-b185-39291303cb3e.png)
![show dff_asyncres](https://user-images.githubusercontent.com/110479456/219815236-95f12707-5a94-42a1-ba6d-a18a148ff0cc.png)

* dff library mapping is done.

![dfflibmap](https://user-images.githubusercontent.com/110479456/219815664-cf2ec64a-2014-4bb1-893e-e349967aefc7.png)

![abc library mapping after dfflibmap](https://user-images.githubusercontent.com/110479456/219815971-2b7d1db2-5ac6-49b4-8c6c-33601cb63bc9.png)


## Day 3
### Labs
![opt labs](https://user-images.githubusercontent.com/110479456/219932425-1929569c-9978-4e97-84f3-56ebf4db7238.png)
![Screenshot from 2023-02-19 06-39-38](https://user-images.githubusercontent.com/110479456/219933127-3d1b2565-8447-40e0-bae8-4db33d42d8a7.png)
![Screenshot from 2023-02-19 07-02-17](https://user-images.githubusercontent.com/110479456/219933902-21e01f82-9796-4cbc-ba20-2801be8cd48b.png)


**command for constant propagation and optimization**

//execute this after synthesis step

![pg-30 opt_clean -purge](https://user-images.githubusercontent.com/110479456/219800339-9b6328a9-669f-4c25-bf6f-735c360b00c7.png)

* read_verilog opt_check
* synth -top opt_check
* show opt_check
![Screenshot from 2023-02-19 06-26-11](https://user-images.githubusercontent.com/110479456/219932692-a68040c9-4513-4d32-b910-6a08dc7196a3.png)
* before optimization:

![Screenshot from 2023-02-19 06-28-29](https://user-images.githubusercontent.com/110479456/219932770-9ad945de-60d3-4787-8418-ddc789ae6edd.png)







## Day 4 : GLS [Gate Level Simulation]
### caveats with Blocking statements:
 * In the second case only one flop is realized.

![caveats with blocking statements](https://user-images.githubusercontent.com/110479456/219934134-c028c708-87e5-493f-8c84-c18a97d82bd2.png)

* Therefore, always prefer to use non-blocking statements for sequential ckt designs.


![GLS labs1](https://user-images.githubusercontent.com/110479456/219817334-ab5adb79-55e0-493b-820d-e83f2e840193.png)
![RTL simulation](https://user-images.githubusercontent.com/110479456/219817832-662acfab-34ad-486a-9ccb-5a017b08a3df.png)
![RTL sim](https://user-images.githubusercontent.com/110479456/219817992-a52cdba2-ada4-4594-8a1e-4a4e51db645d.png)
![synth for sim](https://user-images.githubusercontent.com/110479456/219818622-a532320c-1fd2-45a7-a63b-c13c3cabf43f.png)

* after writing the netlsit,we need to simulate it as show in the below image.
* Note: same testbench can be used for RTL simulation & synthesis netlist simulation 

**iverilog $PATH/primitives.v $PATH/sky130_fd_sc_hd.v design_netlist tb_design**

![netlsist synthesized sim](https://user-images.githubusercontent.com/110479456/219818479-ee49a88d-f409-4e2a-aeb8-d26e8dabd20f.png)

### Labs:
![Day 4 Lab](https://user-images.githubusercontent.com/110479456/219819322-36936c51-b814-41a2-b2cf-70272e65fbeb.png)


## Day 5
![Day 5 Labs](https://user-images.githubusercontent.com/110479456/219819226-d34e9353-5ac0-4899-8b40-298fbaf58319.png)

![incomp_if v](https://user-images.githubusercontent.com/110479456/219995414-9361ce4b-1f12-48f5-ba8b-8e5d1fb67342.png)
![Screenshot from 2023-02-20 02-28-13](https://user-images.githubusercontent.com/110479456/219995731-b601cd32-55db-4e91-a37a-36b71bce87a2.png)

![Screenshot from 2023-02-20 02-30-43](https://user-images.githubusercontent.com/110479456/219996051-a2eb547d-f249-4763-b330-9a6627976e3a.png)
![Screenshot from 2023-02-20 02-31-23](https://user-images.githubusercontent.com/110479456/219996129-c974f58f-65bf-44fb-9045-2a406f8c1802.png)
* **D-latch is inferred.Though running abc technology mapping, it is not linked to any library model.**

* why is it not able to map from the library?

![Screenshot from 2023-02-20 02-52-09](https://user-images.githubusercontent.com/110479456/219998646-8ae8a859-86a5-4242-9e38-7c6501558cb8.png)

### * [yosys D-Latch mapping fix]( https://github.com/YosysHQ/yosys/issues/1221)


* There is a mistake made in the mapping verilog file 

![Screenshot from 2023-02-20 12-47-53](https://user-images.githubusercontent.com/110479456/220112574-2f8ed5af-cc1f-43cf-99a9-6211ce77742c.png)

![image](https://user-images.githubusercontent.com/110479456/220112453-ee2e187c-767e-4c2b-a5ac-fa19fcf4af55.png)

![image](https://user-images.githubusercontent.com/110479456/220112359-6331bf3a-7c35-4a6f-8624-797cdb07313d.png)
 
![image](https://user-images.githubusercontent.com/110479456/220112278-6ebf005d-7909-4133-873c-6fc1578b46bb.png)


*  Corrected here:

![image](https://user-images.githubusercontent.com/110479456/220112890-56bb80c0-54b8-4cf1-8a99-f34754bac5f6.png)


![image](https://user-images.githubusercontent.com/110479456/220112829-46937bf1-dc2e-49c0-abfd-926ac0f2d0ee.png)

![image](https://user-images.githubusercontent.com/110479456/220112970-e94ac74e-b480-45a5-b8cf-af575ebf7afb.png)

![image](https://user-images.githubusercontent.com/110479456/220113007-0efaf0e8-4d1d-43f9-99a9-16efac4da379.png)

## NOTE: The D-Latch inferred above is not from the .lib . It is the one we defined and mapped through **_techmap -map test_map.v_**

