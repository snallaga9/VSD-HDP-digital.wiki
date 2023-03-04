# Radix-2 4-bit Booth's Multiplier

[github repo: radix-2 4-bit Booth's multiplier](https://github.com/YASHWANT98/iiitb_r2_4bit_bm)

* **DUNIT_DELAY=#1** delay is the unit output delayed by 1 time_unit(ps in our case which is marked in the waveform) 
![Screenshot from 2023-03-04 23-35-39](https://user-images.githubusercontent.com/110479456/222933519-b5c48ef8-bcc3-4434-9eae-bb9d661fd74e.png)




# GLS vs RTL simulation issue 

![image](https://user-images.githubusercontent.com/110479456/222905555-12d0e45d-73aa-4150-917c-97d24289a94f.png)
* X propagation in GLS simulation

### solution:
https://github.com/google/skywater-pdk/issues/297

https://github.com/google/skywater-pdk/issues/298
* after the above corrections in the model file

**run: iverilog -DFUNCTIONAL -DUNIT_DELAY=#1 your_design.v your_tb.v $PATH/primitives.v $PATH_to_verilog_model/sky130_fd_sc_hd.v**

![image](https://user-images.githubusercontent.com/110479456/222905698-c71b935a-b8ab-4bf7-8f32-af4437e83bea.png)
