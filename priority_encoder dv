module priority_encoder_2bit (
    input  wire [3:0] req,
    output wire [1:0] code,
    output wire       valid
);
    assign valid = (req != 4'b0000);
    
    assign code = (req[3] == 1'b1) ? 2'b11 :
                  (req[2] == 1'b1) ? 2'b10 :
                  (req[1] == 1'b1) ? 2'b01 : 2'b00;
endmodule
