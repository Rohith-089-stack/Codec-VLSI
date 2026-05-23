# Codec-VLSI
module traffic_controller(
input clk,
input reset,
input emergency,

output reg [2:0] roadA,
output reg [2:0] roadB
);

parameter S0=0,S1=1,S2=2,S3=3,S4=4;

reg [2:0] state;
reg [4:0] timer;

always @(posedge clk or posedge reset)
begin

if(reset)
begin
state<=S0;
timer<=0;
end

else
begin

if(emergency)
state<=S4;

else
begin

timer<=timer+1;

case(state)

S0:
if(timer==10)
begin
state<=S1;
timer<=0;
end

S1:
if(timer==3)
begin
state<=S2;
timer<=0;
end

S2:
if(timer==10)
begin
state<=S3;
timer<=0;
end

S3:
if(timer==3)
begin
state<=S0;
timer<=0;
end

S4:
if(!emergency)
state<=S0;

endcase
end
end
end


always @(*)
begin

case(state)

S0:
begin
roadA=3'b001;
roadB=3'b100;
end

S1:
begin
roadA=3'b010;
roadB=3'b100;
end

S2:
begin
roadA=3'b100;
roadB=3'b001;
end

S3:
begin
roadA=3'b100;
roadB=3'b010;
end

S4:
begin
roadA=3'b001;
roadB=3'b100;
end

endcase
end

endmodule


module tb; //testbench code 

reg clk;
reg reset;
reg emergency;

wire [2:0] roadA;
wire [2:0] roadB;

traffic_controller DUT(
clk,
reset,
emergency,
roadA,
roadB
);

always #5 clk=~clk;

initial
begin

clk=0;
reset=1;
emergency=0;

#10 reset=0;

#100 emergency=1;

#50 emergency=0;

#200 $stop;

end

endmodule