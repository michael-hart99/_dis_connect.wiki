The signalling server plays the role of moving crucial information between the different clients. This includes information on what to display or the stream connection information.

<br>
<p align="center">
 <img alt="Diagram of Assorted Signals" src="https://github.com/michael-hart99/_dis_connect/blob/master/images/Assrtd_Signals.png" title="Assorted Signals">
</p>

In the above diagram, you can observe the signalling process for 'Begin Video', 'Blackout', 'Allow Streaming', and 'Reset'. This communication is from the Controller and to the audience, sending a signal for what to display on the audience's device.

<br>
<p align="center">
 <img alt="Diagram of Client 'Begin Stream'" src="https://github.com/michael-hart99/_dis_connect/blob/master/images/Client_Begin_Stream.png" title="Client's Begin Stream">
</p>

In the above diagram, you can observe the signalling process for 'Begin Stream' from the audience. This communication is from the audience to the Stream Host. This signals the exchange of connection information between the audience and the Stream Host, consisting of multiple other similar signals not pictured.

<br>
<p align="center">
 <img alt="Diagram of Controller 'Begin Stream'" src="https://github.com/michael-hart99/_dis_connect/blob/master/images/Controller_Begin_Stream.png" title="Controller's Begin Stream">
</p>

In the above diagram, you can observe the signalling process for 'Begin Stream' from the Controller. This communication is from the Controller to the Projector. This signals the exchange of connection information between the Controller and the Projector, consisting of multiple other similar signals not pictured.

<br>
<p align="center">
 <img alt="Diagram of WebRTC Stream" src="https://github.com/michael-hart99/_dis_connect/blob/master/images/Streaming_Diagram.png" title="Streaming Diagram">
</p>

In the above diagram, you can observe the data flow after streaming begins. As you can see, the data is transmitted directly to the recipient, without need to go through the Signalling Server.