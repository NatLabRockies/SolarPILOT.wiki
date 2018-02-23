SolarPILOT consists of several software packages described in the [SolarPILOT readme](https://github.com/NREL/SAM/blob/develop/README.md).

Its dependencies are:

- C++ standard libraries
- wxWidgets 3.1.0

If you are building a full desktop version of SolarPILOT, after setting up your C++ development environment and building wxWidgets 3.1.0, you should always build the packages in the following order to meet the dependency requirements:

1. GoogleTest
2. LK
3. WEX
4. SSC
5. SolTrace
6. SolarPILOT

The WEX, SSC, and SolTrace builds each include special standalone applications:

- WEX: DView, LKscript.

- SSC: SDKtool, TCSconsole, which include the LKscript. TCSconsole also includes DView.

- SolTrace: SolTrace app.

<table>
<tr><th>Package</th><th>Libraries used by SolarPILOT</th><th>Dependencies</th></tr>
<tr><td>LK</td><td>All</td><td>wxWidgets</td></tr>
<tr><td>WEX</td><td>wex, lkscript<td>wxWidgets, LK</td></tr>
<tr><td>SSC</td><td>nlopt, shared</td><td>LK, WEX; GoogleTest</td></tr>
<tr><td>SolTrace</td><td>coretrace</td><td>wxWidgets, LK, WEX</td></tr>
<tr><td>SolarPILOT</td><td>All</td><td>wxWidgets, LK, WEX, SolTrace </td></tr>
<tr><td>SAM</td><td></td><td>wxWidgets, LK, WEX, SSC</td></tr>
</table>
