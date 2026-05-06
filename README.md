`timescale 1ns / 1ps

module mealy_101_overlapp(
    input clk,
    input reset,
    input x,
    output reg y
);

    reg [1:0] state, next_state;

    // State register
    always @(posedge clk or posedge reset) begin
        if (reset)
            state <= 2'b00;
        else
            state <= next_state;
    end

    // Next state + output logic (Mealy)
    always @(*) begin
        y = 0; // default

        case(state)

            2'b00: begin
                if (x) next_state = 2'b01;
                else   next_state = 2'b00;
            end

            2'b01: begin
                if (x) next_state = 2'b01;
                else   next_state = 2'b10;
            end

            2'b10: begin
                if (x) begin
                    next_state = 2'b01;
                    y = 1;   // OUTPUT HERE
                end
                else begin
                    next_state = 2'b00;
                end
            end

            default: next_state = 2'b00;

        endcase
    end

endmodule
