Communicating with the simulator, SimConnect or otherwise, is hard - and i found from another projected to be unreliable. 

Instead, a neat little product exists called FSUIPC which provides a simplified universal interface for talking with the Sim via WASM. The full product need not be purchased to use this or other external tools, the standalone WASM module is all that's needed. (~~cite / test needed~~)

However that still can be a bit cumbersome to talk to, and is limited to applications running on the same PC as the simulator. To give the program more wiggle room to be ran on an external client and further simplify communication, I use FSUIPC Web Socket Server which hosts a JS based API over a standard web socket.

So,
> Flight Sim => FSUIPC WASM => FSUIPC Web Socket Server => FlightSimHelper.