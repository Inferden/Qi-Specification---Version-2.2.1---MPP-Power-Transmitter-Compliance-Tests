# Qi Specification

# MPP Power Transmitter Compliance Tests

![](images/3a754077cdb82bc2ba28a3281ba64e707d1e58321768d810490c5a4e1cfd1527.jpg)

<details>
<summary>natural_image</summary>

Green stylized logo resembling a lowercase 'q' with a dot above, no text or symbols present.
</details>

Version 2.2.1

## COPYRIGHT

© 2025 by the Wireless Power Consortium. All rights reserved.

The Qi Specification, MPP Power Transmitter Compliance Tests, is published by the Wireless Power Consortium and has been prepared by the members of the Wireless Power Consortium. Reproduction in whole or in part is prohibited without express and prior written permission of the Wireless Power Consortium.

## DISCLAIMER

The information contained herein is believed to be accurate as of the date of publication, but is provided “as is” and may contain errors. The Wireless Power Consortium makes no warranty, express or implied, with respect to this document and its contents, including any warranty of title, ownership, merchantability, or fitness for a particular use or purpose. Neither the Wireless Power Consortium, nor any member of the Wireless Power Consortium will be liable for errors in this document or for any damages, including indirect or consequential, from use of or reliance on the accuracy of this document. For any further explanation of the contents of this document, or in case of any perceived inconsistency or ambiguity of interpretation, contact: info@wirelesspowerconsortium.com.

## Contents

## 1. General 14

1.1 Structure of the Qi Specification 14  
1.2 Scope 16  
1.3 Compliance 16  
1.4 References 16  
1.5 Conventions 17

1.5.1 Notation of numbers 17  
1.5.2 Tolerances 17  
1.5.3 Fields in a data packet 17  
1.5.4 Notation of text strings 18  
1.5.5 Short-hand notation for data packets 18

1.6 Power Profiles 19

## 2. Power Transmitter Compliance Tests 23

2.1 General Description 23

2.1.1 Compliance Testing Overview (Informative) 23  
2.1.2 Glossary 23

## 3. Defaults 26

3.1 Applicability 26  
3.2 Default behaviours 26  
3.3 Default environmental constraints 26  
3.4 PTx Power Supply 26  
3.5 Power transmitter product positioning 26

3.5.1 Active Referencing using Signal Strength 26  
3.5.2 Alignment Check 27  
3.5.3 Maximum Coupling measurement 27

3.6 Inconclusive tests 28  
3.7 Fail tests 29  
3.8 Termination of tests 29  
3.9 Eye Diagram Measurement Defaults 29

3.9.1 Detection of Power Throttling for the PTxDUT 29  
3.9.2 MPP#THERMAL\_PUCK General Principles for use during compliance testing 29

## 4. Self-Declaration Form 30

4.1 MPP.PTX.SD.CLOAK\_INIT 30

4.1.1 Purpose 30  
4.1.2 Applicability 30  
4.1.3 Setup 30  
4.1.4 Test Procedure 31  
4.1.5 Test Result 31

4.2 MPP.PTX.SD.PTX\_INIT\_CLOAK\_EXIT 32

4.2.1 Purpose 32  
4.2.2 Applicability 32  
4.2.3 Setup 32  
4.2.4 Test Procedure 32  
4.2.5 Test Result 32

4.3 MPP.PTX.SD.SUPPORTED\_INFORMATION 33

4.3.1 Purpose 33  
4.3.2 Applicability 33  
4.3.3 Setup 33  
4.3.4 Test Procedure 33  
4.3.5 Test Result 33

4.4 TSDF002/01 - Unique PTx Identifier 34

4.4.1 Purpose 34  
4.4.2 Applicability 34  
4.4.3 Setup 34  
4.4.4 Test Procedure 34  
4.4.5 Test Result 34

5. Compliance with mechanical and thermal requirements 35

5.1 MPP.PTX\_THERMAL 35

5.1.1 Purpose 35  
5.1.2 Applicability 35  
5.1.3 Setup 35  
5.1.4 Test procedure 36  
5.1.5 Test results 36

6. Compliance with magnetic requirements 38

6.1 TMBX100/01 - MPP.PTX.LQK\_Measurement 38

6.1.1 Purpose 38  
6.1.2 Applicability 38  
6.1.3 Setup 38  
6.1.4 Test Procedure 40  
6.1.5 Test Result 41  
6.1.6 Additional Test - TMBX200/01 41

6.2 TMBX300/02 - MPP.PTX.LQK\_Measurement 42

6.2.1 Purpose 42  
6.2.2 Applicability 42  
6.2.3 Setup 42  
6.2.4 Test Procedure 44  
6.2.5 Test Result 44  
6.2.6 Additional Test - TMBX400/02 - MPP.PTX.LQK\_Measurement 44

6.3 TMBX100/02 - MPP.PTX.Manual\_Attach\_K-measurement 45

6.3.1 Purpose 45  
6.3.2 Applicability 45  
6.3.3 Setup 45  
6.3.4 Test Procedure 46

6.3.5 Test Result 46

6.4 TMBX300/03 - MPP.PTX.Manual\_Attach\_K-measurement 47

6.4.1 Purpose 47

6.4.2 Applicability 47

6.4.3 Setup 47

6.4.4 Test Procedure 48

6.4.5 Test Result 48

6.5 MPP.PTX.Magnetic\_Field\_Saturation 49

6.5.1 Purpose 49

6.5.2 Applicability 49

6.5.3 Setup 49

6.5.4 Test procedure 50

6.5.5 Test result 50

6.6 MPP.PTX.Magnet\_Force 51

6.6.1 Purpose 51

6.6.2 Applicability 51

6.6.3 Setup 51

6.6.4 Test procedure 52

6.6.5 Test result 53

7. Compliance with Digital\_Ping 55

7.1 MPP.PTX.POW.Digital\_Ping\_128kHz 55

7.1.1 Purpose 55

7.1.2 Applicability 55

7.1.3 Setup 55

7.1.4 Test Procedure 56

7.1.5 Test Result 57

7.1.6 Additional Test 57

7.2 MPP.PTX.POW.Digital\_Ping\_360kHz 58

7.2.1 Purpose 58

7.2.2 Applicability 58

7.2.3 Setup 58

7.2.4 Test Procedure 59

7.2.5 Test Result 59

7.2.6 Additional Test 59

7.3 MPP.PTX.POW.Cloak\_Ping\_360.LPM.TC1 60

7.3.1 Purpose 60

7.3.2 Applicability 60

7.3.3 Setup 60

7.3.4 Test procedure 60

7.3.5 Test results 60

7.3.6 Additional Tests 61

7.4 MPP.PTX.POW.Digital\_Ping\_128\_HPM.P1 62

7.4.1 Purpose 62

7.4.2 Applicability 62

7.4.3 Setup 62  
7.4.4 Test procedure 63  
7.4.5 Test results 63  
7.4.6 Additional Test 63

7.5 MPP.PTX\_POW\_Digital\_Ping\_128\_HPM\_Reping 64

7.5.1 Purpose 64  
7.5.2 Applicability 64  
7.5.3 Setup 64  
7.5.4 Test procedure 65  
7.5.5 Test results 65

7.6 MPP.PTX.POW.Digital\_Ping\_360.LPM.TC1 66

7.6.1 Purpose 66  
7.6.2 Applicability 66  
7.6.3 Setup 66  
7.6.4 Test procedure 67  
7.6.5 Test results 67  
7.6.6 Additional Tests 68

7.7 MPP.PTX.POW.Digital\_Ping\_360\_OV.LPM.TC1 69

7.7.1 Purpose 69  
7.7.2 Applicability 69  
7.7.3 Setup 69  
7.7.4 Test procedure 69  
7.7.5 Test results 69  
7.7.6 Additional Tests 70

7.8 MPP.PTX.POW.Cloak\_Ping\_360\_OV.LPM.TC1 71

7.8.1 Purpose 71  
7.8.2 Applicability 71  
7.8.3 Setup 71  
7.8.4 Test procedure 71  
7.8.5 Test results 72  
7.8.6 Additional Tests 72

## 8. Compliance with K-est requirements 73

8.1 MPP.PTX.POW.K-Est.P1 73

8.1.1 Purpose 73  
8.1.2 Applicability 73  
8.1.3 Setup 73  
8.1.4 Test procedure  
8.1.5 Test results 74  
8.1.6 Additional Test 74

8.2 MPP.PTX.POW.K-Est\_HPM.P1 75

8.2.1 Purpose 75  
8.2.2 Applicability 75  
8.2.3 Setup 75  
8.2.4 Test procedure 75

8.2.5 Test results 75  
8.2.6 Additional Test 76

## 8.3 MPP.PTX.NEG.POW.KEST\_SLIDING 77

8.3.1 Purpose 77  
8.3.2 Applicability 77  
8.3.3 Setup 77  
8.3.4 Test procedure 77  
8.3.5 Test results 78

## 9. Compliance with power delivery requirements 79

## 9.1 MPP.PTX.POW.GUARANTEED\_POWER.P1 79

9.1.1 Purpose 79  
9.1.2 Applicability 79  
9.1.3 Setup 79  
9.1.4 Test Procedure 80  
9.1.5 Test Result 80  
9.1.6 Additional Tests 80

## 9.2 MPP.PTX.POW.VRECT\_CONTROL 81

9.2.1 Purpose 81  
9.2.2 Applicability 81  
9.2.3 Setup 81  
9.2.4 Test Procedure 82  
9.2.5 Test Result 82  
9.2.6 Additional Test 83

## 9.3 MPP.PTX.POW.MAX\_GAIN\_SWEEP\_PROCEDURE 84

9.3.1 Applicability 84  
9.3.2 Setup 84  
9.3.3 Test Procedure 85  
9.3.4 Test Result 85

## 9.4 MPP.PTX.POW.OVP\_DUE\_TO\_LOADDUMP\_ON\_RECEIVER 86

9.4.1 Purpose 86  
9.4.2 Applicability 86  
9.4.3 Setup 86  
9.4.4 Test Procedure 87  
9.4.5 Test Result 87  
9.4.6 Additional Tests 87

## 9.5 MPP.PTX.POW.VRECT\_LIGHTLOADLINE\_CHECK 88

9.5.1 Purpose 88  
9.5.2 Applicability 88  
9.5.3 Setup 88  
9.5.4 Test Procedure 89  
9.5.5 Test Result 89  
9.5.6 Additional Tests 89

## 9.6 MPP.PTX.POW.DITHER\_FREQ\_DEVIATION 90

9.6.1 Purpose 90

9.6.2 Applicability 90  
9.6.3 Setup 90  
9.6.4 Test Procedure 91  
9.6.5 Test Result 91

## 9.7 MPP.PTX.POW.PR\_MAX 92

9.7.1 Purpose 92  
9.7.2 Applicability 92  
9.7.3 Setup 92  
9.7.4 Test Procedure 93  
9.7.5 Test Result 93  
9.7.6 Additional Tests 93

## 9.8 MPP.PTX.POW.OCP 94

9.8.1 Purpose 94  
9.8.2 Applicability 94  
9.8.3 Setup 94  
9.8.4 Test Procedure 95  
9.8.5 Test Result 95  
9.8.6 Additional Tests 95

## 9.9 MPP.PTX.POW.RESTRICTED\_MODE 96

9.9.1 Purpose 96  
9.9.2 Applicability 96  
9.9.3 Setup 96  
9.9.4 Test Procedure 97  
9.9.5 Test Result 97

## 9.10 MPP.PTX.POW.GUARANTEED\_POWER.MPP25.P1 98

9.10.1 Purpose 98  
9.10.2 Applicability 98  
9.10.3 Setup 98  
9.10.4 Test procedure 99  
9.10.5 Test results 99  
9.10.6 Additional Tests 99

## 9.11 MPP.PTX.POW.GUARANTEED\_POWER.MPP15.P1 100

9.11.1 Purpose 100  
9.11.2 Applicability 100  
9.11.3 Setup 100  
9.11.4 Test procedure 101  
9.11.5 Test results 101  
9.11.6 Additional Tests 101

## 9.12 MPP.PTX.POW.GUARANTEED\_POWER.MODEXCAP.LPM.P1 102

9.12.1 Purpose 102  
9.12.2 Applicability 102  
9.12.3 Setup 102  
9.12.4 Test procedure 103  
9.12.5 Test results 103  
9.12.6 Additional Tests 104

## 9.13 MPP.PTX.POW.G\_C0.NPM 105

9.13.1 Purpose 105  
9.13.2 Applicability 105  
9.13.3 Setup 105  
9.13.4 Test procedure 105  
9.13.5 Test results 107  
9.13.6 Additional Tests 107

## 9.14 MPP.PTX.POW.GAIN\_LINEARIZATION.TC1 108

9.14.1 Purpose 108  
9.14.2 Applicability 108  
9.14.3 Setup 108  
9.14.4 Test procedure 108  
9.14.5 Test results 109  
9.14.6 Additional Tests 109

## 9.15 MPP.PTX.POW.POWER\_MODE\_TIMING\_LPM 110

9.15.1 Purpose 110  
9.15.2 Applicability 110  
9.15.3 Setup 110  
9.15.4 Test procedure 111  
9.15.5 Test results 111  
9.15.6 Additional Tests 112  
9.15.7 MPP.PTX.POW.OVP\_FAST\_RECOVERY.TC1 113

## 10. Compliance with MPP-Legacy receivers 115

## 10.1 MPP.PTX.POW.LEGACY\_PRX 115

10.1.1 Purpose 115  
10.1.2 Applicability 115  
10.1.3 Setup 115  
10.1.4 Test Procedure 116  
10.1.5 Test Result 116  
10.1.6 Additional Test 116

## 11. Compliance with communications physical layer requirements 117

## 11.1 MPP.PTX.PHY.ASK\_DEMOD.ILOAD\_P1 117

11.1.1 Purpose 117  
11.1.2 Applicability 117  
11.1.3 Setup 117  
11.1.4 Test Procedure 118  
11.1.5 Test Result 118  
11.1.6 Additional Tests 119

## 11.2 MPP.PTX.PHY.ASK\_FCLK.LOW 120

11.2.1 Purpose 120  
11.2.2 Applicability 120  
11.2.3 Setup 120  
11.2.4 Test Procedure 121  
11.2.5 Test Result 121

11.2.6 Additional Tests 121

11.3 MPP.PTX.PHY.ASK\_PREAMBLE.SHORT 122

11.3.1 Purpose 122

11.3.2 Applicability 122

11.3.3 Setup 122

11.3.4 Test Procedure 123

11.3.5 Test Result 123

11.3.6 Additional Tests 123

11.4 MPP.PTX.PHY.ASK\_ENCODING.PARITYBITS 124

11.4.1 Purpose 124

11.4.2 Applicability 124

11.4.3 Setup 124

11.4.4 Test Procedure 125

11.4.5 Test Result 125

11.4.6 Additional Tests 125

11.5 MPP.PTX.PHY.FSK\_MOD.TC1 126

11.5.1 Purpose 126

11.5.2 Applicability 126

11.5.3 Setup 126

11.5.4 Test Procedure 127

11.5.5 Test Result 128

11.6 MPP.PTX.PHY.FSK\_MOD.TC3 129

11.6.1 Purpose 129

11.6.2 Applicability 129

11.6.3 Setup 129

11.6.4 Test Procedure 130

11.6.5 Test Result 131

11.7 MPP.PTX.PHY.FSK\_PATTERN\_NOPREAMBLE 132

11.7.1 Purpose 132

11.7.2 Applicability 132

11.7.3 Setup 132

11.7.4 Test Procedure 133

11.7.5 Test Result 133

11.8 MPP.PTX.PHY.ASK\_DEMOD\_360.LPM.P1 134

11.8.1 Purpose 134

11.8.2 Applicability 134

11.8.3 Setup 134

11.8.4 Test procedure 134

11.8.5 Test results 135

11.8.6 Additional Tests 135

12. Compliance with communications protocol requirements 140

12.1 General Comms Test 140

12.1.1 MPP.PTX.CPX.GENCOM.MPP\_PRIORITY 140

12.2 Ping/Configuration Phase Tests 142

12.2.1 MPP.PTX.CPX.PNG.RX\_IDENTIFICATION.TC1 142

12.2.2 MPP.PTX.CPX.PNG.RX\_IDENTIFICATION.TC2 144

12.2.3 MPP.PTX.CPX.PNG.RX\_IDENTIFICATION.TC3 146

12.2.4 MPP.PTX.CPX.PNG.RX\_IDENTIFICATION.TC4 148

12.2.5 MPP.PTX.CPX.PNG.T\_NOPOWER 150

12.2.6 MPP.PTX.CPX.PNG.T\_NOPOWER\_RESET 152

12.2.7 MPP.PTX.CPX.PNG.DP\_LEVEL\_ERROR 154

12.2.8 MPP.PTX.CPX.PNG.VMC.MPP.001 156

12.2.9 MPP.PTX.CPX.PNG.VMC.MPP.013 158

## 12.3 Negotiation Phase Tests 160

12.3.1 MPP.PTX.CPX.NEG.ERROR\_STATUS.TC1 160

12.3.2 MPP.PTX.CPX.NEG.ERROR\_STATUS\_RESET 162

12.3.3 MPP.PTX.CPX.NEG.ENTRY\_INIT 164

12.3.4 MPP.PTX.CPX.NEG.MAX\_NEGOTIABLE\_POWER 166

12.3.5 MPP.PTX.CPX.NEG.PHASE\_ENTRY\_FSK.TC1 168

12.3.6 MPP.PTX.CPX.NEG.PING\_REENTRY\_FSK.TC1 170

12.3.7 MPP.PTX.CPX.NEG.FSK\_TRESPONSE.TC1 172

12.3.8 MPP.PTX.CPX.NEG.FREQ\_SEL 174

12.3.9 MPP.PTX.CPX.NEG.MIN\_NEG\_FLOW.TC1 176

12.3.10 MPP.PTX.CPX.NEG.PCP.TC1 178

12.3.11 MPP.PTX.CPX.NEG.PCH.TC1 180

12.3.12 MPP.PTX.CPX.NEG.PCH.TC2 181

12.3.13 MPP.PTX.CPX.NEG.PCH.TC3 182

12.3.14 MPP.PTX.CPX.NEG.ILL.001 183

12.3.15 MPP.PTX.CPX.NEG.SRQ\_EXPECTED\_RESPONSES.TC1 187

12.3.16 MPP.PTX.CPX.NEG.ECAP\_CAL.TC1 189

12.3.17 MPP.PTX.CPX.NEG.MODECAP\_MODEXCAP.TC1 190

12.3.18 MPP.PTX.CPX.NEG.SRQ\_EXPECTED\_RESPONSES.TC2 193

12.3.19 MPP.PTX.CPX.NEG.RESTRICTED\_PROTOCOL\_VERSION.TC1 195

12.3.20 MPP.PTX.CPX.NEG.PROTOCOL\_VERSION.TC1 202

## 12.4 Power Transfer Phase Tests 207

12.4.1 MPP.PTX.CPX.POW.XCE\_HANDLING.TC1 207

12.4.2 MPP.PTX.CPX.POW.XCE\_HANDLING.TC2 209

12.4.3 MPP.PTX.CPX.POW.XCE\_HANDLING.TC3 211

12.4.4 MPP.PTX.CPX.POW.XCE\_HANDLING.TC4 213

12.4.5 MPP.PTX.CPX.POW.XCE\_TIMEOUT 215

12.4.6 MPP.PTX.CPX.POW.PLA\_HANDLING.TC1 217

12.4.7 MPP.PTX.CPX.POW.PLA\_HANDLING.TC2 219

12.4.8 MPP.PTX.CPX.POW.PLA\_TIMEOUT 221

12.4.9 MPP.PTX.CPX.POW.RESTRICTED\_MODE\_ONLY 223

12.4.10 MPP.PTX.CPX.POW.RESTRICTED\_TO\_FULL\_POWERON 225

12.4.11 MPP.PTX.CPX.POW.TNEGTRANSITION\_TIMEOUT 228

12.4.12 MPP.PTX.CPX.POW.RESTRICTED\_TO\_FULL\_POWEROFF 230

12.4.13 MPP.PTX.CPX.POW.ADVERTISE\_MPP\_SUPPORT 232

12.4.14 MPP.PTX.CPX.POW.ILLEGAL\_PACKET.001 234

12.4.15 MPP.PTX.CPX.POW.RENEGOTIATION 236

12.4.16 MPP.PTX.CPX.POW.ECAP\_UPDATE 238  
12.4.17 MPP.PTX.CPX.POW.Calibration.TC1 240  
12.4.18 MPP.PTX.CPX.POW.Calibration.TC3 242  
12.4.19 MPP.PTX.CPX.POW.MAX\_NEGOTIABLE\_POWER 245

## 12.5 Cloak Phase Tests 247

12.5.1 MPP.PTX.CPX.CLOAK.ENTER\_CLOAK.TC1 247  
12.5.2 MPP.PTX.CPX.CLOAK.EXIT\_CLOAK\_NATURAL 250  
12.5.3 MPP.PTX.CPX.CLOAK.EXIT\_CLOAK\_ILL\_PACKET.001 252  
12.5.4 MPP.PTX.CPX.CLOAK.EXIT\_CLOAK\_TIMEOUT 255  
12.5.5 MPP.PTX.CPX.CLOAK.ENTER\_CLOAK\_TX\_INIT 257  
12.5.6 MPP.PTX.CPX.CLOAK.EXIT\_CLOAK\_TX\_INIT 259  
12.5.7 MPP.PTX.CPX.CLOAK.DETECT\_PING 261  
12.5.8 MPP.PTX.CPX.CLOAK.EXIT\_CLOAK\_UNEXPECTED\_ID 263  
12.5.9 MPP.PTX.CPX.CLOAK.EXIT\_TIMEOUT\_RESET.TC1 265  
12.5.10 MPP.PTX.CPX.CLOAK.EXIT\_OBJECT\_REMOVAL 267  
12.5.11 MPP.PTX.CPX.CLOAK.ENTER\_CLOAK.TC6 269

## 12.6 Extended Data Stream Tests 270

12.6.1 MPP.PTX.CPX.XDATAS.DTS\_TIMING 270  
12.6.2 MPP.PTX.CPX.XDATAS.ERROR\_SADC\_SADT.TC2 272  
12.6.3 MPP.PTX.CPX.XDATAS.CRC16\_CHECK 274  
12.6.4 MPP.PTX.CPX.XDATAS.CLOAK\_COMPATIBILITY 276  
12.6.5 MPP.PTX.CPX.XDATAS.ILL\_DATA\_STREAM 278  
12.6.6 MPP.PTX.CPX.XDATAS.CRC16\_REPORT 280  
12.6.7 MPP.PTX.CPX.XDATAS.CRC16\_ERROR\_HANDLING 282  
12.6.8 MPP.PTX.CPX.XDATAS.REPEATED\_SADT 284  
12.6.9 MPP.PTX.CPX.XDATAS.REPEATED\_SADC.TC1 286

## 12.7 Other MPP Tests 288

12.7.1 MPP.PTX.CPX.MISC.GET\_RESPONSE 288  
12.7.2 MPP.PTX.CPX.MISC.GET\_RESPONSE\_TIME 290  
12.7.3 MPP.PTX.CPX.MISC.DSR\_PROP.TC1 292

## 13. Compliance with authentication requirements 294

## 13.1 Power Transmitter Compliance Tests book 294

## 14. Compliance with Foreign Object Detection requirements 295

## 14.1 Pre-power transfer test 295

14.1.1 MPP.PTX.FOD.BEFOREPOWER\_FO\_PRESENT.TC1 295  
14.1.2 MPP.PTX.FOD.BEFOREPOWER\_FO\_PRESENT.TC2 298  
14.1.3 MPP.PTX.FOD.BEFOREPOWER\_RESPONSE\_VALID\_DEVICE.TC1 301  
14.1.4 MPP.PTX.FOD.BEFOREPOWER\_RESPONSE\_VALID\_DEVICE.TC2 304  
14.1.5 MPP.PTX.FOD.MATEDQ\_PREPOWER\_DETECTION.TC1 307  
14.1.6 MPP.PTX.FOD.MPLA2.DPLOSS\_PARAMETER\_CLEAR\_CHECK.TC1 310  
14.1.7 MPP.PTX.FOD.MPLA2\_BEFOREPOWER\_FO\_PRESENT\_RFO1.TC1 312  
14.1.8 MPP.PTX.FOD.MPLA2\_BEFOREPOWER\_FO\_PRESENT\_RFO3.TC1 314  
14.1.9 MPP.PTX.FOD.MPLA2.BEFOREPOWER\_RESPONSE\_VALID\_DEVICE\_THROTTLE.TC1 317

14.1.10 MPP.PTX.FOD.MPLA2.BEFOREPOWER\_RESPONSE\_VALID\_DEVICE\_NOT\_THROTTLE.TC1 322

14.2 In-power transfer test 327

14.2.1 MPP.PTX.FOD.MPLA\_PARAM\_CHECK 327

14.2.2 MPP.PTX.FOD.RESPONSE\_VALID\_DEVICE.TC1 329

14.2.3 MPP.PTX.FOD.RESPONSE\_VALID\_DEVICE.TC2 332

14.2.4 MPP.PTX.FOD.RESPONSE\_LOAD\_RAMP 335

14.2.5 MPP.PTX.FOD.RESPONSE\_FO\_PRESENT 337

14.2.6 MPP.PTX.FOD.INPOWER\_FO\_HEATING.TC1 339

14.2.7 MPP.PTX.FOD.INPOWER\_FO\_HEATING.TC2 342

14.2.8 MPP.PTX.FOD.INPOWER\_FO\_HEATING.TC3 345

14.2.9 MPP.PTX.FOD.MATEDQ\_CAL\_ENTER\_CHECK 347

14.2.10 MPP.PTX.FOD.MPLA2\_PARAM\_CHECK 349

14.2.11 MPP.PTX.FOD.MPLA2\_RESPONSE\_VALID\_DEVICE\_THROTTLE.TC1 351

14.2.12 MPP.PTX.FOD.MPLA2\_RESPONSE\_VALID\_DEVICE\_NOT\_THROTTLE.TC1 355

14.2.13 MPP.PTX.FOD.MPLA2\_RESPONSE\_LOAD\_RAMP

14.2.14 MPP.PTX.FOD.MPLA2\_RESPONSE\_FO\_PRESENT 360

14.2.15 MPP.PTX.FOD.MPLA2\_INPOWER\_FO\_HEATING\_RFO1.TC1 362

14.2.16 MPP.PTX.FOD.MPLA2\_INPOWER\_FO\_HEATING\_RFO2.TC1 364

14.2.17 MPP.PTX.FOD.DPLOSS\_BEFORE\_CAL\_NEGOTIABLE\_POWER 367

14.2.18 MPP.PTX.FOD.DPLOSS\_CAL\_TIMEOUT\_CHECK.TC1 368

14.2.19 MPP.PTX.FOD.DPLOSS\_INPOWER\_FO\_HEATING.TC1 370

14.2.20 MPP.PTX.FOD.DPLOSS\_CALIBRATION\_VALID\_DEVICE\_THROTTLE.TC1 372

14.2.21 MPP.PTX.FOD.DPLOSS\_CALIBRATION\_VALID\_DEVICE\_NOT\_THROTTLE.TC1 375

14.2.22 MPP.PTX.FOD.DPLOSS\_CALIBRATION\_VALID\_DEVICE\_THROTTLE\_B.TC1 377

14.2.23 MPP.PTX.FOD.DPLOSS\_EXTENDED\_CALIBRATION.TC1 380

14.2.24 MPP.PTX.FOD.DPLOSS\_CAL\_PRESERVE 382

14.2.25 MPP.PTX.FOD.MPLA2\_THROTTLE\_DURING\_CALIBRATION 384

15. Additional Compliance 386

## 1. General

The Wireless Power Consortium (WPC) is a worldwide organization that aims to develop and promote global standards for wireless power transfer in various application areas. An important application area comprises flat-surface devices such as mobile phones and chargers operating at power levels up to 25 W.

## 1.1 Structure of the Qi Specification

## General documents

l Introduction  
l Glossary, Acronyms, and Symbols  
l Technical System Overview

## System description documents

l Mechanical, Thermal, and User Interface  
l Power Delivery  
l Communications Physical Layer  
l Communications Protocol  
l Foreign Object Detection  
l NFC Tag Protection  
l Authentication Protocol  
l MPP System Specification  
l MPP Communications Protocol  
l Magnetic Covers  
l Active Alignment System  
l Thermal Management Protocol

## Reference design documents (informative)

l Power Transmitter Reference Designs  
l Power Receiver Design Examples

## Compliance testing documents

l Power Transmitter Test Tools  
l Power Receiver Test Tools  
l Power Transmitter Compliance Tests  
l Power Receiver Compliance Tests  
l MPP Power Transmitter Test Tools  
l MPP Power Receiver Test Tools  
l MPP Power Transmitter Compliance Tests  
l MPP Power Receiver Compliance Tests  
l APP PTx Compliance Tests  
l MC-PRx Compliance Tests

NOTE: The compliance testing documents are restricted and require signing in to the WPC members’ website. All other specification documents are available for download on both the WPC public website and the WPC website for members.

## 1.2 Scope

The Qi Specification, MPP Power Transmitter Compliance Tests (this document) defines the tests used to ensure that a Power Transmitter Product conforms with the MPP Power Profile requirements in the Qi Specification, such as mechanical, thermal, user interface, power delivery, communications (physical layer and protocol), Foreign Object Detection, etc.

NOTE: Additional tests that show compliance with (local) regulations are outside the scope of this document.

## 1.3 Compliance

All provisions in the Qi Specification are mandatory, unless specifically indicated as recommended, optional, note, example, or informative. Verbal expression of provisions in this Specification follow the rules provided in ISO/IEC Directives, Part 2.

Table 1 - Verbal forms for expressions of provisions

<table><tr><td>Provision</td><td>Verbal form</td></tr><tr><td>requirement</td><td>“shall” or “shall not”</td></tr><tr><td>recommendation</td><td>“should” or “should not”</td></tr><tr><td>permission</td><td>“may” or “may not”</td></tr><tr><td>capability</td><td>“can” or “cannot”</td></tr></table>

## 1.4 References

For undated references, the most recently published document applies. The most recent WPC publications can be downloaded from http://www.wirelesspowerconsortium.com. In addition, the Qi Specification references documents listed below. Documents marked here with an asterisk (\*) are restricted and require signing in to the WPC website for members.

Product Registration Procedure Web page\*  
l Qi Product Registration Manual, Logo Licensee/Manufacturer\*  
l Qi Product Registration Manual, Authorized Test Lab\*  
Power Receiver Manufacturer Codes,\* Wireless Power Consortium  
The International System of Units (SI), Bureau International des Poids et Mesures  
l Verbal forms for expressions of provisions, International Electotechnical Commission

For regulatory information about product safety, emissions, energy efficiency, and use of the frequency spectrum, visit the regulatory environment page of the WPC members’ website.

## 1.5 Conventions

## 1.5.1 Notation of numbers

l Real numbers use the digits 0 to 9, a decimal point, and optionally an exponential part.  
l Integer numbers in decimal notation use the digits 0 to 9.  
l Single bit values use the words ZERO and ONE.

l Integer numbers in hexadecimal notation use the hexadecimal digits $_ 0$ to $9$ and $\mathtt { A }$ to ${ \mathrm { F } } ,$ and are prefixed by $" 0 \mathrm { x } " $ unless explicitly indicated otherwise.

## 1.5.2 Tolerances

Unless indicated otherwise, all numeric values in the Qi Specification are exactly as specified and do not have any implied tolerance.

## 1.5.3 Fields in a data packet

A numeric value stored in a field of a data packet uses a big-endian format. Bits that are more significant are stored at a lower byte offset than bits that are less significant. Table 2 and Figure 1 provide examples of the interpretation of such fields.

Table 2 - Example of fields in a data packet (table)

<table><tr><td></td><td> $b_7$ </td><td> $b_6$ </td><td> $b_5$ </td><td> $b_4$ </td><td> $b_3$ </td><td> $b_2$ </td><td> $b_1$ </td><td> $b_0$ </td></tr><tr><td> $B_0$ </td><td colspan="8">(msb)</td></tr><tr><td> $B_1$ </td><td colspan="8">16-bit Numeric Data Field (lsb)</td></tr><tr><td> $B_2$ </td><td colspan="5">Other Field</td><td colspan="3">(msb)</td></tr><tr><td> $B_3$ </td><td colspan="7">16-bit Numeric Data Field (lsb)</td><td>Field</td></tr></table>

![](images/5fe77799cf00220f66469532c5426fcd4f4f0d6e8fb23898bfb1b42461c36aea.jpg)

<details>
<summary>text_image</summary>

16-bit Numeric Data Field
b₁₅ b₁₄ b₁₃ b₁₂ b₁₁ b₁₀ b₉ b₈ b₇ b₆ b₅ b₄ b₃ b₂ b₁ b₀
B₀ B₁
10-bit Numeric Data Field
b₉ b₈ b₇ b₆ b₅ b₄ b₃ b₂ b₁ b₀
B₂ B₃
</details>

Figure 1 - Examples of fields in a data packet

## 1.5.4 Notation of text strings

Text strings consist of a sequence of printable ASCII characters (i.e. in the range of 0x20 to 0x7E) enclosed in double quotes ("). Text strings are stored in fields of data structures with the first character of the string at the lowest byte offset, and are padded with ASCII NUL (0x00) characters to the end of the field where necessary.

EXAMPLE: The text string “WPC” is stored in a six-byte fields as the sequence of characters 'W', 'P', 'C', NUL, NUL, and NUL. The text string “M:4D3A” is stored in a six-byte field as the sequence 'M', ':', '4', 'D', '3', and 'A'.

## 1.5.5 Short-hand notation for data packets

In many instances, the Qi Specification refers to a data packet using the following shorthand notation: <MNEMONIC>/<modifier>

In this notation, <MNEMONIC> refers to the data packet's mnemonic defined in the Qi Specification, Communications Protocol, and <modifier> refers to a particular value in a field of the data packet. The definitions of the data packets in the Qi Specification, Communications Protocol, list the meanings of the modifiers.

For example, EPT/cc refers to an End Power Transfer data packet having its End Power Transfer code field set to 0x01.

## 1.6 Power Profiles

A power profile defines a set of mandatory and optional features that determine the compliance properties exposed at an active area of a PTx product, a PRx product, or a magnetic cover. Table 3 and Table 4 define the available PTx Power Profiles. Table 5 and Table 6 define the available PRx Power Profiles. Table 7 defines the available Magnetic Cover Power Profiles.

Table 3 - PTx Power Profiles

<table><tr><td rowspan="2">Feature</td><td colspan="3">PTx Power Profiles</td></tr><tr><td>BPP</td><td>EPP5</td><td>EPP</td></tr><tr><td>Potential Load Power</td><td>5 W</td><td>5 W</td><td>8/12/15 W</td></tr><tr><td>Magnetic Attachment</td><td>no</td><td>no</td><td>no</td></tr><tr><td>Active Alignment</td><td>option</td><td>option</td><td>option</td></tr><tr><td>Baseline Protocol</td><td>yes</td><td>yes</td><td>yes</td></tr><tr><td>Extended Protocol</td><td>no</td><td>yes</td><td>yes</td></tr><tr><td>Magnetic Protocol</td><td>no</td><td>no</td><td>no</td></tr><tr><td>Authentication</td><td>no</td><td>option</td><td>yes</td></tr></table>

Table 4 - PTx Power Profiles (continued)

<table><tr><td rowspan="2">Feature</td><td colspan="6">PTx Power Profiles</td></tr><tr><td>MPP</td><td>MPP15</td><td>MPP25</td><td>APP</td><td>APP15</td><td>APP25</td></tr><tr><td>Potential Load Power</td><td>15 W</td><td>15 W</td><td>25 W</td><td>15 W</td><td>15 W</td><td>25 W</td></tr><tr><td>Magnetic Attachment</td><td>yes</td><td>yes</td><td>yes</td><td>no</td><td>no</td><td>no</td></tr><tr><td>Active Alignment</td><td>no</td><td>no</td><td>no</td><td>yes</td><td>yes</td><td>yes</td></tr><tr><td>Baseline Protocol</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td></tr><tr><td>Extended Protocol</td><td>option</td><td>option</td><td>option</td><td>option</td><td>option</td><td>option</td></tr><tr><td>Magnetic Protocol</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td></tr><tr><td>Authentication</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td></tr><tr><td>Power Modes</td><td>no</td><td>yes</td><td>yes</td><td>no</td><td>yes</td><td>yes</td></tr><tr><td>Gain Linearization</td><td>no</td><td>yes</td><td>yes</td><td>no</td><td>yes</td><td>yes</td></tr><tr><td>Open air Q FOD</td><td>option</td><td>option</td><td>option</td><td>option</td><td>option</td><td>option</td></tr><tr><td>Mated Q FOD</td><td>no</td><td>yes</td><td>yes</td><td>no</td><td>yes</td><td>yes</td></tr><tr><td>MPLA FOD</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td><td>yes</td></tr><tr><td>MPLA2 FOD</td><td>no</td><td>yes</td><td>yes</td><td>no</td><td>yes</td><td>yes</td></tr><tr><td>FOD Delta Ploss calibration</td><td>no</td><td>option</td><td>yes</td><td>no</td><td>option</td><td>yes</td></tr><tr><td>Thermal management</td><td>no</td><td>option</td><td>option</td><td>no</td><td>option</td><td>option</td></tr></table>

NOTE: MPP and APP are maintained for backwards compatibility with v2.1 and below.

Table 5 - PRx Power Profiles

<table><tr><td rowspan="2">Feature</td><td colspan="2">PRx Power Profiles</td></tr><tr><td>BPP</td><td>EPP</td></tr><tr><td>Rated Load Power</td><td>up to 5 W</td><td>up to 15 W</td></tr><tr><td>Magnetic Attachment</td><td>option</td><td>option</td></tr><tr><td>Baseline Protocol</td><td>yes</td><td>yes</td></tr><tr><td>Extended Protocol</td><td>no</td><td>yes</td></tr><tr><td>Magnetic Protocol</td><td>no</td><td>no</td></tr><tr><td>Authentication</td><td>no</td><td>option</td></tr></table>

Table 6 - PRx Power Profiles (continued)

<table><tr><td rowspan="2">Feature</td><td colspan="3">PRx Power Profiles</td></tr><tr><td>MPP</td><td>MPP15</td><td>MPP25</td></tr><tr><td>Rated Load Power</td><td>up to 15 W</td><td>up to 15 W</td><td>up to 25 W</td></tr><tr><td>Magnetic Attachment</td><td>yes</td><td>yes</td><td>yes</td></tr><tr><td>Baseline Protocol</td><td>yes</td><td>yes</td><td>yes</td></tr><tr><td>Extended Protocol</td><td>option</td><td>option</td><td>option</td></tr><tr><td>Magnetic Protocol</td><td>yes</td><td>yes</td><td>yes</td></tr><tr><td>Authentication</td><td>option</td><td>option</td><td>option</td></tr><tr><td>Power Modes</td><td>no</td><td>yes</td><td>yes</td></tr><tr><td>Gain Linearization</td><td>no</td><td>option</td><td>option</td></tr><tr><td>Mated Q FOD</td><td>no</td><td>yes</td><td>yes</td></tr><tr><td>MPLA FOD</td><td>yes</td><td>yes</td><td>yes</td></tr><tr><td>MPLA2 FOD</td><td>no</td><td>yes</td><td>yes</td></tr><tr><td>FOD Delta Ploss calibration</td><td>no</td><td>option</td><td>yes</td></tr><tr><td>Thermal management</td><td>no</td><td>option</td><td>option</td></tr></table>

NOTE: MPP is maintained for backwards compatibility with v2.1 and below.

Table 7 - Magnetic Cover Power Profiles

<table><tr><td rowspan="2">Feature</td><td colspan="2">MC Power Profiles</td></tr><tr><td>MCPE</td><td>MCPM</td></tr><tr><td>Feedthrough magnet</td><td>no</td><td>yes</td></tr><tr><td>Termination magnet</td><td>yes</td><td>no</td></tr></table>

Following are definitions for the various features:

l Potential Load Power:

l The value of the Potential Load Power field in any transmitted CAP data packet

Rated Load Power:

l The highest guaranteed load power level that the PRx attempts to negotiate.

l Magnetic attachment:

l A form of guided positioning where the PRx product attaches to the PTx product using magnets. This method typically increases the accuracy of the alignment between the PTx and PRx coils when mated, resulting in an optimized power transfer.

NOTE: The Qi Specification does not allow BPP and EPP PTx products to contain magnets in the interface volume.

l Active alignment: The process of aligning the centre of the PTx product's coil to within a radius of 2 mm from the centre of the PRx product's coil.

l Baseline Protocol: A power transfer protocol that which uses Power Receiver-to-Power Transmitter communications only.  
l The Communications Physical Layer book defines the low-level formats of data bits, data bytes, and data packets.  
l The Communications Protocol book defines the payloads of the data packets and their use in the power transfer protocols.  
l Extended Protocol: A power transfer protocol that supports bi-directional communications and enhanced Foreign Object Detection (FOD) features, as well as data transport stream functionality and authentication options.  
l Magnetic Protocol: A power transfer protocol that relies on the presence of magnetic attachment or active alignment functionality for more efficient power transfer. It supports two operating modes:  
l Restricted Mode: One-way communications (PRx to PTx) with limited power levels.  
l Full Mode: Bi-directional communications enabling negotiation of higher power levels and improved FOD.  
l Authentication: A tamper-resistant protocol by which a power receiver can verify the identity of a Power Transmitter.  
l Termination magnets: Magnets within a magnetic cover that block the propagation of the magnetic attachment field to the PRx.  
l Feedthrough magnets: Magnets within a magnetic cover that circulate the magnetic attachment field through the PRx.  
l Power Modes: Power delivery optimisations designed to maximise efficiency and performance within specific power ranges.  
l Gain Linearization: A control error calculation method that speeds up convergence of the power level control.  
l Open air Q FOD: A pre-power foreign object detection method used to detect the presence of foreign objects placed on the PTx prior to mating the PRx.  
l Mated Q FOD: A pre-power foreign object detection method used to detect the presence of foreign objects when the PTx and PRx are mated.  
l MPLA FOD: A method to detect the presence of foreign objects that uses power loss accounting during the power transfer.  
l MPLA2 FOD: An enhanced version of MPLA FOD.  
l FOD Delta Ploss calibration: A method to detect the presence of foreign objects that uses a calibrated power loss during the power transfer.  
l Thermal Management: A method of controlling the temperature of PTx and PRx products.

## 2. Power Transmitter Compliance Tests

## 2.1 General Description

## 2.1.1 Compliance Testing Overview (Informative)

The tests defined in this document are intended to determine compliance of a Power Transmitter Product to the MPP Specification. A pre-requisite for MPP Compliance tests is that the PTx complies with the BPP Compliance tests.

Execution of the compliance tests for a Power Transmitter Product requires the use of a Test Power Receiver as defined in Qi Specification, MPP Power Transmitter Test Tools. This Qi Specification, MPP Power Transmitter Compliance Tests document defines the required and optional compliance tests for Power Transmitter Products. The applicability of these tests depends on the capabilities of the product being tested. This is explicitly indicated in the definition of each test. Some tests are marked as optional and are applicable only if the documentation of the product that is being tested indicates that it supports the option.

This compliance test guarantees MPP devices interoperability within the state space of 2 mm radius, 2 mm zaxis separation from the center of the PTx coil (or active area). Implementations may operate outside this minimum state space, so test cases for FO heating requirements include testing over the full active area and z axis separations (which may be greater than the minimum state space) that the implementation supports.

## 2.1.2 Glossary

## 2.1.2.1 Definitions

Magnetic Power Profile (MPP): An extension to BPP that features magnets that guarantee tight alignment of the power transmitter and receiver, which enables safe power transfer up to 15W while also mitigating key fob interference.

MPP power loss accounting (MPLA): An extension to power loss accounting (used in BPP), that uses a model of the physics of the wireless power system to improve accuracy. It enables the PTx and PRx to take temperature and the impact of friendly metal into account (i.e. compensate for these), with a large ecosystem in mind.

Extended Received Power Packet (PLA): The packet that an MPP PRx sends to an MPP PTx containing the received power and rectified power values.

Open-Air Ping: The open-air Q test provides a method for detecting Foreign Objects placed on top of a Power Transmitter Product before a Power Receiver Product is brought into the Operating Volume. Refer to Annex B in the Foreign Object Detection book for further detail.

Sub Harmonic Oscillation (SHO): Oscillation at a sub-harmonic frequency of the operating frequency induced by saturation of the PRx ferrite.

2x2 cylinder: A cylinder with a radius of 2 mm and a height of 2 mm, from the center of the PTx coil.

2.1.2.2 Acronyms

<table><tr><td>Term</td><td>Meaning</td><td>Comment</td></tr><tr><td>PTx</td><td>Power Transmitter</td><td></td></tr><tr><td>PRx</td><td>Power Receiver</td><td></td></tr><tr><td>TPT</td><td>Test Power Transmitter</td><td></td></tr><tr><td>TPR</td><td>Test Power Receiver</td><td></td></tr><tr><td>SSVMAX</td><td>Maximum Signal Strength</td><td></td></tr><tr><td>CTMB</td><td>Compliance Test Magnetics Boundary</td><td></td></tr><tr><td>VNA</td><td>Vector Network Analyser</td><td></td></tr><tr><td>UI</td><td>Unit Interval</td><td></td></tr><tr><td>ASK</td><td>Amplitude Shift Keying</td><td></td></tr><tr><td>XCEV</td><td>Extended Control Error Value</td><td></td></tr><tr><td>FO</td><td>Foreign Object</td><td></td></tr><tr><td>FSK</td><td>Frequency Shift Keying</td><td></td></tr><tr><td>MPLA</td><td>MPP Power Loss Accounting</td><td></td></tr></table>

2.1.2.3 Symbols

<table><tr><td>Symbol</td><td>Name</td><td>Comment</td></tr><tr><td>Vrect</td><td>PRx rectified DC output voltage</td><td></td></tr><tr><td> $L_{TX}\ and\ L'_{TX}$ </td><td>The inductance of PTx coil module when it&#x27;s in open air ( $L_{TX}$ ) or when it&#x27;s mated with a PRx ( $L'_{TX}$ )</td><td></td></tr><tr><td> $L_{RX}\ and\ L'_{RX}$ </td><td>The inductance of PRx coil module when it&#x27;s in open air ( $L_{RX}$ ) or when it&#x27;s mated with a PTx ( $L'_{RX}$ )</td><td></td></tr><tr><td> $R_{TX}\ and\ R'_{TX}$ </td><td>The resistance of PTx coil module when it&#x27;s in open air ( $R_{TX}$ ) or when it&#x27;s mated with a PRx ( $R'_{TX}$ )</td><td></td></tr><tr><td> $R_{RX}\ and\ R'_{RX}$ </td><td>The resistance of PRx coil module when it&#x27;s in open air ( $R_{RX}$ ) or when it&#x27;s mated with a PTx ( $R'_{RX}$ )</td><td></td></tr><tr><td>Ki</td><td>Inductive coupling factor</td><td>It&#x27;s an unitless quantity between 0 and 1. The inductive coupling factor then is equal to: $K_i = \frac{M}{\sqrt{L'_TX L'_RX}}$ where, M is the mutual inductance.</td></tr><tr><td>Kr</td><td>Resistive coupling factor</td><td>See MPP System Specification Resistive Coupling Factor Section for definition of Kr and explanation of why it&#x27;s needed.</td></tr></table>

## 2.1.2.4 Global Procedure Definition

In order to simplify writing the test procedures, the following global procedure definitions are used throughout the document.

Wait until control stabilises: This is characterised by |XCEV| ≤ 1, for 5 consecutive XCE packets and within a maximum period of 60 seconds, unless otherwise noted.

## 3. Defaults

## 3.1 Applicability

Where test applicability is stated as “MPP PTx products”, this also includes MPP15 and MPP25 PTx products.

## 3.2 Default behaviours

If PTx responds to an XCE with a NAK, TPR shall request PTx regulation control status at least once.

## 3.3 Default environmental constraints

Control the ambient temperature of the Power Receiver Product and any RFO to be in the $2 3 ^ { \circ } \mathrm { C } \pm 5 ^ { \circ } \mathrm { C }$ range.

## 3.4 PTx Power Supply

l External AC-DC Power Supply capable of 15 V or more (e.g. USB-C PD)  
l PTx in-built AC-DC power supply

OR

## 3.5 Power transmitter product positioning

With magnetic alignment, the placement of the power transmitter is guaranteed within the 2 mm radius. For test that requires reference to the origin $\left( \mathbf { x } , \mathbf { y } , \mathbf { z } = 0 , 0 , 0 \right)$ , an active referencing needs to be done at the start of the test. Active referencing is done by making use of the reported Signal Strength Value during the Digital Ping.

## 3.5.1 Active Referencing using Signal Strength

This procedure determines the (0, 0) position for most compliance tests.

A fixture is required to adjust the position of the PTxDUT and TPR with a precision of 0.1 mm.

1. Configure the TPR to stop sending any data packets to the PTxDUT.  
2. Configure the TPR to show the operator the Signal Strength Values it sends, clearly indicating its data refreshes with the transmission of consecutive SIG data packets.  
Strength Value to be shown is the one that the TPR sends as part of an uninterrupted data packet sequence that includes the CFG data packet.  
4. Mate the PTxDUT and the TPR at their magnetically aligned position, and let it initiate Digital Ping.  
NOTE: In cases where the PTxDUT stops sending Digital Pings, separate the PTxDUT and TPR and remate them. Alternatively, power cycling the PTxDUT might produce the same result.  
5. Record the Signal Strength Value from the first Digital Ping, and the current X and Y position of the fixture.  
6. While keeping the PTxDUT at the Y position from (4), record the Signal Strength Value at the following X positions relative to the X position in $4 ) \ ( \mathrm { m m } ) : - 2 . 5 , - 2 . 2 , - 2 . 0 , - 1 . 6 , - 1 . 2 , 0 . 0 , + 1 . 2 , + 1 . 6 , + 2 . 0 , + 2 . 2 , + 2 . 5 .$ .  
7. Move the PTxDUT to the X position from (4), record the Signal Strength Value at the following Y positions relative to the Y position in (4) (mm): -2.5, -2.2, -2.0, -1.6, -1.2, 0.0, +1.2, +1.6, +2.0, +2.2, +2.5.  
8. Fit the data from (5) with a quadratic function, record the X position of the peak of the parabola as the X position when the PTx and TPR are perfectly aligned.

9. Fit the data from (6) with a quadratic function, record the Y position of the peak of the parabola as the Y position when the PTx and TPR are perfectly aligned.  
10. Repeat steps (5-8) once more, but use the X and Y positions calculated in steps (7-8) rather than the initial position from step (4).  
11. Record the X and Y position from (9) and moving forward use this as the r=0 mm position where the PTxDUT and the TPR are aligned. This is referred to as the active referenced center position.  
12. Record the Signal Strength Value at the active referenced center position as SSVMAX.  
13. For tests requiring other z-height, use a spacer and repeat the above steps to get the active referenced r=0 mm position.

![](images/4705af2558cb39da948d2cf1c7441ff96eb5124f857e97a3a863c34263ff415e.jpg)

<details>
<summary>line chart</summary>

| Fixture X Position (mm) | Signal Strength |
| ----------------------- | --------------- |
| -2.5                    | 174             |
| -2.0                    | 176             |
| -1.5                    | 179             |
| -1.0                    | 181             |
| 0.0                     | 182.23          |
| 1.0                     | 181             |
| 2.0                     | 179             |
| 2.5                     | 175             |
</details>

Figure 2 - Example of finding the active referenced r=0 mm position (step 5 & 7)

## 3.5.2 Alignment Check

Unless indicated otherwise, perform this procedure at the start of each test.

1. Place the PTx on the TPR using the coordinates derived from the Active Referencing test.  
2. Let the PTx initiate Digital Ping.  
3. Unless indicated otherwise, the test is inconclusive if Signal Strength is not within 1% of SSVMAX.

## 3.5.3 Maximum Coupling measurement

This procedure determines the (0, 0) position for some compliance tests.

1. Place the Power Transmitter Product coil sample on the approximate centre of the TPR coil.  
NOTE: Coil assembly requirement mentioned in MPP.PTX.LQK\_Measurement.  
2. Using an LCR meter, measure the coupling factor of the set-up as described in MPP.PTX.LQK\_Measurement Test Procedure.  
3. Move the PTx using the caliper adjustment (refer to Test Tool capability) until the highest coupling factor is achieved.  
4. Record the highest coupling location Value as Kmax.

## 3.6 Inconclusive tests

A test is inconclusive if any one of the following conditions applies:

l The Power Transmitter does not initiate a Digital Ping.  
l The Power Transmitter terminates the Digital Ping before the TPR can complete sending a data packet.  
l The Power Transmitter does not send MPP or NAK response pattern following CFG data packet.  
l The Power Transmitter stops the power transfer unexpectedly unless specified on a specific test.  
l MPP15: The Power Transmitter reports a Negotiable Load Power level less than the Potential Load Power level for the active power mode, unless there is a foreign object present.  
l MPP25: The Power Transmitter reports a Negotiable Load Power level less than the Potential Load Power level for the active power mode, unless there is a foreign object present. This applies only after a successful Delta Ploss calibration.  
l The Power Transmitter does not go into expected MPP mode, like 360 kHz when negotiated for 360 kHz.  
l The Power Transmitter reports a Potential Load Power Level that is anything other than that stated on the self declaration form.  
l Any CAL\_OP\_RSP returns a [Status = 1, 2, or 3]  
l The Power Transmitter responds MSS[FAIL] to a mode select request.  
l The Power Transmitter removes the power signal before it sends ACK/ATN to CLOAK.

## 3.7 Fail tests

In addition to the failed criteria on each test, a test is failed if any one of the following conditions applies:

l Reserved bits (except Mfg reserve) on a packet is set to 1  
l Packet sending retries reaches the timeout  
l Certain steps in the test procedure cannot be reached (e.g. can't reach a specified load)  
l If any of the pass criteria are not met.

## 3.8 Termination of tests

A TPR or operator may stop executing a test as soon as the collected data makes the pass, fail, or inconclusive verdict of the test irrefutable.

## 3.9 Eye Diagram Measurement Defaults

Eye diagram tests are used in a number of Power Transmitter Compliance tests. The eye diagram shall be prepared as described in the MPP Power Transmitter Test Tools specification with the following settings:

l X-axis shall be the Power Signal cycle count  
l Y-axis shall be the filtered Power Signal period $\mathrm { T _ { C , f i l t } }$ (see individual Test Procedures for details)  
l The Unit Interval (UI) shall be set to 64 Power Signal cycles unless otherwise stated (see individual Test Procedures for details)  
l The width of the vertical sampling window shall be 16 cycles (i.e. 25% of the default UI).

## 3.9.1 Detection of Power Throttling for the PTxDUT

The PTxDUT is throttling power when PRECT does not increase by 50 mW or more during the tpla\_active window while sending NAK to PLA/PLA\_2 data packets.

The PTxDUT is not throttling power when PRECT does not decrease by 50 mW or more during the tpla\_active window while sending ACK to PLA/PLA\_2 data packets.

## 3.9.2 MPP#THERMAL\_PUCK General Principles for use during compliance testing

When the Thermal Puck is used to measure the surface temperature of the PTx, the centre of the thermal puck shall be aligned with the centre of the TPR coil within ±1 mm. This may be achieved through the use of a Thermal Puck Positioner Tool as described in MPP Power Transmitter Test Tools, Annex K.

It is important to also ensure a consistent and repeatable environment. This means that:

The PTx is subject to a thermal environment that is representative of a real world use case, this means the heat generated by the PTx which would normally be conducted into the PRx, is not unfairly removed from the system by heatsink or forced air convection. For many products this means minimising contact with positioning jigs and table surfaces. In this way, it is thermally insulated from any conductive heat transfer surface. The PTx interface surface shall touch only is the outer flat borosilicate glass side of the Thermal Puck, and no other.  
l The system should be placed in an environment with natural air convection, avoiding external fans (fans that are not part of the PTx product).

## 4. Self-Declaration Form

## 4.1 MPP.PTX.SD.CLOAK\_INIT

## 4.1.1 Purpose

The purpose of this section is for the Manufacturer to provide documentation on how to prepare the Power Transmitter Product in a state where it initiates Cloaking.

## 4.1.2 Applicability

All MPP Power Transmitter Products that support PTx initiated cloak.

## 4.1.3 Setup

Test Tools

N/A

Measurements

N/A

Differences from the default configuration

N/A

Positioning

N/A

## 4.1.4 Test Procedure

1. Check if Manufacturer declare Power Transmitter product's support to initiating cloaking.  
2. Check Manufacturer's instruction how to set PTx to initiate cloaking for different reasons stated in the FSK CLOAK packet including the wait time for it to start (e.g. increase temperature using heat source to trigger cloak: reason=Thermally constrained).

## 4.1.5 Test Result

## Pass

The test passes if Manufacturer declare PTx's support to initiating cloaking and instructions provided allow the PTx to initiate cloaking.

## Fail

The test fails if Manufacturer declare PTx's support to initiating cloaking but instructions provided did not allow the PTx to initiate cloaking.

## 4.2 MPP.PTX.SD.PTX\_INIT\_CLOAK\_EXIT

## 4.2.1 Purpose

The purpose of this section is for the Manufacturer to provide documentation on declaring support for PTx initiated cloak exit and on how to prepare the Power Transmitter Product in a state where it sends ATN in response to ASK CLOAK.

## 4.2.2 Applicability

l All MPP15 Power Transmitter Products  
l All MPP25 Power Transmitter Products

## 4.2.3 Setup

## Test Tools

N/A

## Measurements

N/A

## Differences from the default configuration

N/A

## Positioning

N/A

## 4.2.4 Test Procedure

1. Check manufacturer's declaration on support for PTx initiating Cloak exit.  
2. Check manufacturer's instruction to set PTx to initiate Cloak exit (e.g. removal heat source that triggered the PTx to cloak:reason=Thermally constrained).

## 4.2.5 Test Result

## Pass

The test passes if Manufacturer declare PTx's support to initiating cloak exit and also provided the way to trigger the PTx to initiate cloak exit by responding ATN to ASK CLOAK.

## Fail

The test fails if above conditions are not met.

## 4.3 MPP.PTX.SD.SUPPORTED\_INFORMATION

## 4.3.1 Purpose

The purpose of this section is for the Manufacturer to declare supported information that the PRx may request.

## 4.3.2 Applicability

All Power Transmitter Products.

## 4.3.3 Setup

Test Tools

N/A

Measurements

N/A

Differences from the default configuration

N/A

Positioning

N/A

## 4.3.4 Test Procedure

N.A.

## 4.3.5 Test Result

## Pass

The test passes if Manufacturer declared supported information:

1. Supported MPP PTx Prop Packets.  
2. Information supported in GET() request.

## Fail

The test fails if PRx is NOT able to satisfy above conditions.

## 4.4 TSDF002/01 - Unique PTx Identifier

## 4.4.1 Purpose

This test verifies requirement TSDF002/01.

It checks that the Unique ID bit is correctly set in the PTx XID data packet.

## 4.4.2 Applicability

l MPP power transmitter products that use the Unique Identifier, as stated on the self-declaration form.  
l APP power transmitter products that use the Unique Identifier, as stated on the self-declaration form.

## 4.4.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

Default.

Measurements:

Output of the FSK demodulator

Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 4.4.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Let the TPR send a GET[PTx XID] data packet.

## 4.4.5 Test Result

Pass:

The test passes if and only if the $b _ { 0 }$ bit in byte $B _ { 0 }$ of the PTx XID data packet, is set to ONE.

Fail:

The test fails if the $b _ { 0 }$ bit in byte $B _ { 0 }$ of the PTx XID data packet is set to anything other than ONE.

Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 5. Compliance with mechanical and thermal requirements

## 5.1 MPP.PTX\_THERMAL

## 5.1.1 Purpose

This test verifies requirements in Thermal Management Protocol book  THM001: Temperature Limits for the TPR#MPP-THERMAL-PUCK.

The test checks that PTxDUT meets the temperature requirements for each corresponding power level.

## 5.1.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 5.1.3 Setup

## 5.1.3.1 Test Tools

l TPR#MPP4  
l TPR#MPP-THERMAL-PUCK

## 5.1.3.2 Measurements

l PTxDUT surface temperature as measured by TPR#MPP-THERMAL-PUCK (puck\_temp)  
l Ambient temperature (ambient\_temp)  
l PLA\_2 data packets for power measurement

## 5.1.3.3 Differences from the default configuration

l Place the TPR#MPP-THERMAL-PUCK in between the PTxDUT and TPR#MPP4. Ensure the PTx makes direct contact with the flat glass side of the TPR#MPP-THERMAL-PUCK.  
l The ambient temperature is between 20℃ and 25℃.

## 5.1.3.4 Positioning

Mate the TPR on the PTxDUT at position (0, 1.26) as described in Section 3.5.1, Active Referencing using Signal Strength , such that it can reach it's potential load power. No additional spacer other than the TPR#MPP-THERMAL-PUCK.

NOTE: Avoid objects other than the Thermal Puck making contact with the PTxDUT.

## 5.1.4 Test procedure

1. With the PTxDUT mated to the TPR#MPP-THERMAL-PUCK and TPR, power on the PTxDUT, and let the TPR ignore all digital pings from the PTxDUT.  
2. Record the ambient and thermal puck temperature at a rate of at least once every three seconds (1/3 Hz) throughout the duration of the test.  
3. Wait until the puck temperature does not change by more than ±0.2℃ averaged over a 5 minute period.  
4. Detach and re-attach the PTxDUT on top of the thermal puck within 2 seconds, and let the TPR respond to digital pings.  
5. Set the TPR to ramp load power to the PTx ECAP potential load power.  
6. Let the TPR proceed to power transfer phase.  
7. Record the starting time as t0, the ambient temperature as ambient\_temp\_t0, and the puck temperature as puck\_ temp\_t0  
8. Perform Delta Ploss Calibration if the ECAP potential load power is greater than 15 W.  
9. Wait until the first PLA\_2 data packet reports TPR Prect ≥ 14.5 W  
10. Record this time as t1 and wait for 15 min  
11. Set the TPR target load power to 10 W  
12. Wait for 15 min  
13. Set the TPR target load power to 1 W  
14. Wait for 15 min  
15. Set the TPR to request CLOAK[Reason=Generic] and let the system remain in cloak phase for the duration of the test.  
16. Wait for 30 min  
17. Calculate Δ temp = (puck\_temp - ambient\_temp) - (puck\_temp\_t0 - ambient\_temp\_t0)

## 5.1.5 Test results

## 5.1.5.1 Pass

The test passes if and only if all of the following are met:

l TPR PLA\_2[PRECT] ≥ PTx ECAP[Potential Load Power] - 2% for greater than 150 seconds.  
l Absolute puck\_temp does not rise above $4 8 \mathrm { { ^ \circ C } }$ throughout the test  
l Δ temp is below the green temperature limit line in the figure below

l Δ temp rise $\leq 2 5 ^ { \circ } \mathrm { C }$ between t0 and t1+15 min  
l Δ temp rise $\leq 1 5 ^ { \circ } \mathrm { C }$ at $\mathbf { t } 1 + 3 0$ min  
l Δ temp rise $\leq 1 2 ^ { \circ } \mathrm { C }$ at t1+45 min  
l Δ temp rise $: \le 6 ^ { \circ } \mathrm { C }$ at t1+75 min

![](images/0975818bd8c96e135a05416e51f27d1ea368ac13b2d702f7701879b6aa3520d1.jpg)

<details>
<summary>line chart</summary>

| Time (mins) | Temperature Limit (°C) | Δ Temp Measurement (°C) |
|-------------|------------------------|------------------------|
| t₀          | 25                     | 0                      |
| t₁          | 25                     | 15                     |
| t₁+15       | 25                     | 25                     |
| t₁+30       | 15                     | 14                     |
| t₁+45       | 12                     | 10                     |
| t₁+75       | 6                      | 6                      |
</details>

Figure 3 - The temperature requirements over time during the compliance test

## 5.1.5.2 Inconclusive

Ambient temperature measured drifts by more than $\pm 1 ^ { \circ } \mathrm { C }$ from the start of the test.

Refer to Section 3.6, Inconclusive tests , for a list of additional conditions that would render the test inconclusive.

## 6. Compliance with magnetic requirements

## 6.1 TMBX100/01 - MPP.PTX.LQK\_Measurement

## 6.1.1 Purpose

The purpose of this test is to verify the following requirements:

l TMBX101 $( \pmb { L } _ { \mathbf { R } \mathbf { X } } ^ { \prime }$ vs. ${ \pmb { L } } _ { \mathbf { T X } } ^ { \prime }$ boundary at 360 kHz)  
l TMBX102 $( \mathbf { \mathit { R } } _ { \mathbf { \mathit { R } } \mathbf { \mathit { X } } } ^ { \prime }$ vs. $R _ { \mathrm { T X } } ^ { \prime }$ boundary at 360 kHz)  
l TMBX103 $( { L } _ { { \bf T X } } ^ { \prime }$ vs. $\pmb { k _ { \mathrm { i } } }$ boundary at 360 kHz)  
l TMBX104 $( k _ { \mathrm { { r } } }$ range at 360 kHz)  
l TMBX105 $( \pmb { L } _ { \mathbf { R } \mathbf { X } } ^ { \prime }$ vs. $\pmb { k _ { \mathrm { i } } }$ boundary at 360 kHz)  
l TMBX107 $( \pmb { R } _ { \mathbf { R } \mathbf { X } } ^ { \prime }$ vs. $R _ { \mathrm { T X } } ^ { \prime }$ boundary at 128 kHz)  
l TMBX110 $( k _ { \mathrm { r } }$ range at 128 kHz)

## 6.1.2 Applicability

All MPP power transmitter products that do not declare an increased cover thickness.

## 6.1.3 Setup

## Test Tools

l LCR meter equivalent to Keysight E4980A  
l TPR#MPP1-COIL1  
l LCR Compensation Jig  
l RMO attachment

NOTE: It is recommended that there are no metals and/or magnetically conductive materials within a spherical volume with a radius of 70 mm centred on the PTxDUT. The construction of the TPR, PTxDUT, and the lead out wires used for taking measurements are exempt.

## Measurements

l PTx Inductance (mated) ${ \cal L } _ { \mathrm { T X } } ^ { \prime }$  
l PTx Resistance (mated) $R _ { \mathrm { T X } } ^ { \prime }$  
l PRx Inductance (mated) $L _ { \mathrm { R X } } ^ { \prime }$  
l PRx Resistance (mated) $R _ { \mathrm { { R X } } } ^ { \prime }$  
l Mutual Inductance $\pmb { L } _ { \mathbf { M } }$  
l Mutual Resistance $\pmb { R } _ { \mathbf { M } }$

## Differences from the default setup

l The PTxDUT has its coil disconnected from the electronic circuitry.  
l The coil terminals are exposed using lead out wires. The lead out wires are of a length that covers the distance between the coil terminals and the closest edge of the PTxDUT, plus at most 100 mm.  
l Each lead out wire is terminated with a female SMA connector.  
l The LCR compensation jig is connected between the lead out wires and the LCR meter.  
l The TPR has the RMO fitted

NOTE: Manufacturers must declare the inductance and AC resistance of the connection leads for calibration purposes.

## Positioning

Mate the PTxDUT and TPR as described Section 3.5.3, Maximum Coupling measurement .

## 6.1.4 Test Procedure

1. Mate the PTxDUT and TPR.  
2. Measure:

l ${ \pmb { L } } _ { \mathbf { T X } } ^ { \prime }$  
l $L _ { \mathbf { R } \mathbf { X } } ^ { \prime }$  
l $R _ { \mathrm { T X } } ^ { \prime }$  
$R _ { \mathbf { R } \mathbf { X } } ^ { \prime }$ RRX  
l $\pmb { L } _ { \mathbf { M } }$  
l $\mathbf { { \mathit { R } } _ { M } }$

NOTE: Refer to the Measurement Procedure described in the MPP Power Transmitter Test Tools for details on how to perform the measurements.

3. Calculate the magnetic and resistive coupling terms using the following equations:

$$
k = \frac {L _ {\mathrm{M}}}{\sqrt {L _ {\mathrm{TX}} \times L _ {\mathrm{RX}}}}
$$

$$
k _ {\mathrm{r}} = \frac {R _ {\mathrm{M}}}{\sqrt {R _ {\mathrm{TX}} \times R _ {\mathrm{RX}}}}
$$

## 6.1.5 Test Result

## Pass

The test passes if all LQK parameters are within the magnetic boundaries defined in TMBX100, TMBX102, TMBX103, TMBX104, TMBX105, TMBX107, and TMBX101 in the MPP System book.

## Fail

Any of the parameters are outside the limits.

## 6.1.6 Additional Test - TMBX200/01

Apart from the modifications listed below, this test is identical to TMBX100/01 - MPP.PTX.LQK\_Measurement:

## Positioning

The PTxDUT and TPR are mated at the (2, 2) position.

## Pass

The test passes if all LQK parameters are within the magnetic boundaries defined in TMBX201, TMBX202, TMBX203, TMBX204, TMBX205, TMBX207, and TMBX210 in the MPP System book.

## 6.2 TMBX300/02 - MPP.PTX.LQK\_Measurement

## 6.2.1 Purpose

This test verifies requirements:

l TMBX301 $( \pmb { L } _ { \mathbf { R } \mathbf { X } } ^ { \prime } \ \mathrm { v s . } \ \pmb { L } _ { \mathbf { T } \mathbf { X } } ^ { \prime }$ boundary at 360 kHz)  
l TMBX302 $( \pmb { R } _ { \mathbf { R } \mathbf { X } } ^ { \prime }$ vs. $R _ { \mathrm { T X } } ^ { \prime }$ boundary at 360 kHz)  
l TMBX303 $( { L } _ { \mathrm { T X } } ^ { \prime }$ vs. $\pmb { k _ { \mathrm { i } } }$ boundary at 360 kHz)  
l TMBX304 $( k _ { \mathrm { r } }$ range at 360 kHz)  
l TMBX305 $( \pmb { L } _ { \mathbf { R X } } ^ { \prime } \ \mathbf { v s } . \pmb { k _ { i } }$ boundary at 360 kHz)  
l TMBX307 $( R _ { \mathrm { { R X } } } ^ { \prime } \ v s . \ R _ { \mathrm { { T X } } } ^ { \prime }$ boundary at 128 kHz)  
l TMBX310 $( k _ { \mathrm { r } }$ range at 128 kHz)

This test uses a specially prepared version of the PTxDUT that provides external access to its coil terminals.

## 6.2.2 Applicability

MPP PTx products that declare an increased cover thickness.

## 6.2.3 Setup

## Test Tools

l LCR meter equivalent to Keysight E4980A  
l TPR#MPP1-COIL1  
l LCR compensation jig  
l RMO attachment

NOTE: It is recommended that there are no metals and/or magnetically conductive materials within a spherical volume with a radius of 70 mm centred on the PTxDUT. The construction of the TPR, PTxDUT, and the lead out wires used for taking measurements are exempt.

## Measurements

l PTx Inductance (mated) ${ \cal L } _ { \mathrm { T X } } ^ { \prime }$  
l PTx Resistance (mated) $R _ { \mathrm { T X } } ^ { \prime }$  
l PRx Inductance $( \mathrm { m a t e d } ) { \pmb { L } } _ { \mathbf { R X } } ^ { \prime }$  
l PRx Resistance (mated) $R _ { \mathrm { { R X } } } ^ { \prime }$  
l Mutual Inductance $\pmb { L } _ { \mathbf { M } }$  
l Mutual Resistance $\pmb { R } _ { \mathbf { M } }$

## Differences from the default setup

l The PTxDUT has its coil disconnected from the electronic circuitry, and is secured in a fixed position.  
l The coil terminals are exposed using lead out wires. The lead out wires are of a length that covers the distance between the coil terminals and the closest edge of the PTxDUT, plus at most 100 mm.  
l Each lead out wire is terminated with a female SMA connector.

l The LCR compensation jig is connected between the lead out wires and the LCR meter.  
l The TPR has the RMO fitted.

NOTE: Manufacturers to declare the inductance and AC resistance of the connection leads, for calibration purposes.

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.3, Maximum Coupling measurement .

## 6.2.4 Test Procedure

1. Measure:

l ${ \pmb { L } } _ { \mathbf { T X } } ^ { \prime }$  
l $L _ { \mathbf { R } \mathbf { X } } ^ { \prime }$  
l $R _ { \mathrm { T X } } ^ { \prime }$  
l $R _ { \mathbf { R } \mathbf { X } } ^ { \prime }$  
l $\pmb { L } _ { \mathbf { M } }$  
l $\mathbf { { R } _ { M } }$

NOTE: Refer to the Measurement Procedure described in the MPP Power Transmitter Test Tools for details on how to perform the measurements.

2. Calculate the magnetic and resistive coupling terms using the following equations:

$$
k = \frac {L _ {\mathrm{M}}}{\sqrt {L _ {\mathrm{TX}} \times L _ {\mathrm{RX}}}}
$$

$$
k _ {\mathrm{r}} = \frac {R _ {\mathrm{M}}}{\sqrt {R _ {\mathrm{TX}} \times R _ {\mathrm{RX}}}}
$$

## 6.2.5 Test Result

## Pass

The test passes if all LQK parameters are within the magnetic boundaries defined in TMBX301, TMBX302, TMBX303, TMBX304, TMBX305, TMBX307, and TMBX309 in the MPP System book.

## 6.2.6 Additional Test - TMBX400/02 - MPP.PTX.LQK\_Measurement

Apart from the modifications listed below, this test is identical to TMBX300/02 - MPP.PTX.LQK\_Measurement:

## Test Tools

l LCR meter equivalent to Keysight E4980A  
l TPR#MPP1-COIL1  
l LCR compensation jig  
l RMO attachment

## Differences from the default setup

l Place a 2 mm spacer between the PTxDUT and the TPR.

## Pass

The test passes if all LQK parameters are within the magnetic boundaries defined in TMBX401, TMBX402, TMBX403, TMBX404, TMBX405, TMBX407, and TMBX409 in the MPP System book.

## 6.3 TMBX100/02 - MPP.PTX.Manual\_Attach\_K-measurement

## 6.3.1 Purpose

The purpose of this test is to verify that the PTx magnetic coupling $( \pmb { k } )$ , when placed manually on the TPR coil, is within the limit at r=2 mm.

## 6.3.2 Applicability

All MPP power transmitter products that do not declare an increased cover thickness.

## 6.3.3 Setup

## Test Tools

l LCR Meter equivalent to Keysight E4980A  
l TPR#MPP1-COIL1  
l RMO attachment

## Measurements

Coupling measurement at 360 kHz:

l PTx Inductance (mated) ${ \cal L } _ { \mathrm { T X } } ^ { \prime }$  
l PTx Resistance (mated) $R _ { \mathrm { T X } } ^ { \prime }$  
l PRx Inductance $( \mathrm { m a t e d } ) { \pmb { L } } _ { \mathbf { R X } } ^ { \prime }$  
l PRx Resistance (mated) $R _ { \mathrm { { R X } } } ^ { \prime }$  
l Mutual Inductance $\pmb { L } _ { \mathbf { M } }$  
l Mutual Resistance $\mathbf { { \mathit { R } } _ { M } }$

## Differences from the default setup

l The PTxDUT has its coil disconnected from the electronic circuitry.  
l The coil terminals are exposed using lead out wires. The lead out wires are of a length that covers the distance between the coil terminals and the closest edge of the PTxDUT, plus at most 100 mm.  
l Each lead out wire is terminated with a female SMA connector.  
l The LCR compensation jig is connected between the lead out wires and the LCR meter.  
l The TPR has the RMO fitted

NOTE: Manufacturers must declare the inductance and AC resistance of the connection leads for calibration purposes.

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.3, Maximum Coupling measurement .

## 6.3.4 Test Procedure

1. Perform TMBX100/01 - MPP.PTX.LQK\_Measurement at z=0 mm and x, y = (2 mm, 0), (-2 mm, 0), (0, 2 mm), (0, -2 mm).  
2. Get the average magnetic coupling and record it as $\pmb { k } ^ { ( \mathrm { a v g } ) }$ .  
3. Manually place the TPR on the PTxDUT interface surface. Release the TPR when a snapping feedback is observed.  
4. Record coupling measurements using the LCR Meter and the sequence described in the TMBX100/01 - MPP.PTX.LQK\_Measurement test procedure.  
5. Separate the PTxDUT and the TPR.  
6. Repeat steps 3 to 5 until the procedure has been carried out 10 times with a horizontal approach, and 10 times with a vertical approach relative to the PTx coil surface (a total of 20 times).

## 6.3.5 Test Result

## Pass

The test passes if all coupling measurements are greater than $\pmb { k } ^ { ( \mathrm { a v g } ) }$ .

## Fail

The test fails if any of the above parameters are outside the limits.

## 6.4 TMBX300/03 - MPP.PTX.Manual\_Attach\_K-measurement

## 6.4.1 Purpose

The purpose of this test is to verify that the PTx magnetic coupling (  ), when placed manually on the TPR coil, is within the limit at r=2 mm.

## 6.4.2 Applicability

All MPP power transmitter products that declare an increased cover thickness.

## 6.4.3 Setup

## Test Tools

l LCR Meter equivalent to Keysight E4980A  
l TPR#MPP1-COIL1  
l RMO attachment

## Measurements

Coupling measurement at 360 kHz:

l PTx Inductance (mated) ${ \cal L } _ { \mathrm { T X } } ^ { \prime }$  
l PTx Resistance (mated) $R _ { \mathrm { T X } } ^ { \prime }$  
l PRx Inductance $( \mathrm { m a t e d } ) { \pmb { L } } _ { \mathbf { R X } } ^ { \prime }$  
l PRx Resistance (mated) $R _ { \mathrm { { R X } } } ^ { \prime }$  
l Mutual Inductance $\pmb { L } _ { \mathbf { M } }$  
l Mutual Resistance $\mathbf { { \mathit { R } } _ { M } }$

## Differences from the default setup

l The PTxDUT has its coil disconnected from the electronic circuitry.  
l The coil terminals are exposed using lead out wires. The lead out wires are of a length that covers the distance between the coil terminals and the closest edge of the PTxDUT, plus at most 100 mm.  
l Each lead out wire is terminated with a female SMA connector.  
l The LCR compensation jig is connected between the lead out wires and the LCR meter.  
l The TPR has the RMO fitted

NOTE: Manufacturers must declare the inductance and AC resistance of the connection leads for calibration purposes.

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.3, Maximum Coupling measurement .

## 6.4.4 Test Procedure

1. Perform TMBX300/02 - MPP.PTX.LQK\_Measurement at $z = 0$ mm and x, y = (2 mm, 0), (-2 mm, 0), (0, 2 mm), (0, - 2 mm).  
2. Get the average magnetic coupling and record it as $\pmb { k } ^ { ( \mathrm { a v g } ) }$ .  
3. Manually place the TPR on the PTxDUT interface surface. Release the TPR when a snapping feedback is observed.  
4. Record coupling measurements using the LCR Meter and the sequence described in the TMBX300/02 - MPP.PTX.LQK\_Measurement test procedure.  
5. Separate the PTxDUT and the TPR.  
6. Repeat steps 3 to 5 until the procedure has been carried out 10 times with a horizontal approach, and 10 times with a vertical approach relative to the PTx coil surface (a total of 20 times).

## 6.4.5 Test Result

## Pass

The test passes if all coupling measurements are greater than $\pmb { k } ^ { ( \mathrm { a v g } ) }$ .

## Fail

The test fails if any of the above parameters are outside the limits.

## 6.5 MPP.PTX.Magnetic\_Field\_Saturation

## 6.5.1 Purpose

The purpose of this test is to verify that the magnet on the PTx does not saturate the TPR coil.

## 6.5.2 Applicability

All MPP Power Transmitter products

## 6.5.3 Setup

## Test Tools

l LCR meter or Impedance Analyzer  
l TPR#MPP3-COIL1  
l PTx coil (final product with exposed coil)

## Measurements

Measure the following at 360 kHz:

l PTx Inductance (mated) ${ \cal L } _ { \mathrm { T X } } ^ { \prime }$  
l PTx Resistance (mated) $R _ { \mathrm { T X } } ^ { \prime }$  
l PRx Inductance (mated) $L _ { \mathbf { R } \mathbf { X } } ^ { \prime }$  
l PRx Resistance (mated) $R _ { \mathrm { { R X } } } ^ { \prime }$  
l Mutual Inductance $\pmb { L } _ { \mathbf { M } }$  
l Mutual Resistance $\pmb { R } _ { \mathbf { M } }$

## Differences from the default configuration

None.

## Positioning

Position the Power Transmitter Product on the TPR as described in Section 3.5.3, Maximum Coupling measurement

## 6.5.4 Test procedure

1. Measure the free air inductance of TPR coil, measure inductance LTPR#MPP3(FreeAir)  
2. Couple the TPR#MPP3 coil to the PTx coil under test at (x, y, z)=(0 mm,0 mm, 0 mm), measure inductance LTPR#MPP3(0,0,0)  
3. Couple the TPR#MPP3 coil to PTx coil under test at (x, y, z)=(2 mm, 0 mm, 2mm), measure inductance LTPR#MPP3 (2,0,2)  
4. Couple the TPR#MPP3 coil to PTx coil under test at (x, y, z)=(-2 mm, 0 mm, 2 mm), measure inductance LTPR#MPP3(-2,0,2)  
5. Couple the TPR#MPP3 coil to PTx coil under test at (x, y, z)=(0 mm, 2 mm, 2 mm), measure inductance LTPR#MPP3 (0,2,2)  
6. Couple the TPR#MPP3 coil to PTx coil under test at $( x , y , z ) { = } ( 0 \ \mathrm { m m } , - 2 \ \mathrm { m m } , 2 \ \mathrm { m m } )$ , measure inductance LTPR#MPP3(0,-2,2)  
7. Select the minimum of the above four values: $\mathrm { L _ { T P R \# M P P 3 ( 2 , 2 ) } = \ m i n \{ L _ { T P R \# M P P 3 ( 2 , 0 , 2 ) } , } $ , LTPR#MPP3(-2,0,2), LTPR#MPP3 (0,2,2), LTPR#MPP3(0,-2,2)}  
8. Calculate $\Delta \mathrm { L _ { T P R \# M P P ( 0 , 0 ) } } \mathrm { = } \mathrm { ( L _ { T P R \# M P P 3 ( 0 , 0 , 0 ) } \mathrm { - } L _ { T P R \# M P P 3 ( F r e e A i r ) } ) } / \mathrm { \ L _ { T P R \# M P P 3 ( F r e e A i r ) } }$  
9. Calculate $\Delta \mathrm { L } _ { \mathrm { T P R } \# \mathrm { M P P } 3 ( 2 , 2 ) } = ( \mathrm { L } _ { \mathrm { T P R } \# \mathrm { M P P } 3 ( 2 , 2 ) }$ - LTPR#MPP3(FreeAir)) / LTPR#MPP3(FreeAir)

## 6.5.5 Test result

## Pass

The test passes if $\Delta \mathrm { L } _ { \mathrm { T P R \# M P P } ( 0 , 0 ) } \geq 0 . 2$ and $\Delta \mathrm { L } _ { \mathrm { T P R 4 M P P } ( 2 , 2 ) } \geq - 0 . 3$

## Fail

The test fails if $\mathrm { L _ { T P R \# M P P ( 0 , 0 ) } } < 0 . 2$ , and $\mathrm { L _ { T P R \# M P P ( 2 , 2 ) } } < - 0 . 3 .$

## 6.6 MPP.PTX.Magnet\_Force

## 6.6.1 Purpose

The purpose of this test is to verify that the magnet on the PTx exhibits the minimum normal and shear attached force.

## 6.6.2 Applicability

All MPP Power Transmitter products.

## 6.6.3 Setup

## Test Tools

Force Tester

l Recommended equipment for shear force measurement: Thwing-Albert Instrument Company FP-2260 Friction/Peel Tester or equivalent

Force probe affix to below test coils:

l TPR#MPP1-COIL1 (Glass)

## Measurements

Normal and shear force

## Differences from the default configuration

None

## Positioning

Position the PTxDUT on the TPR manually.

## 6.6.4 Test procedure

## 6.6.4.0.1 Normal force test: Free Load method

![](images/99d1866f618a6026799ffa38a52dad1bf32a99dbeae2f74a35cf7c0271c33e4e.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
  A["PTx DUT"] --> B["TPR Coil"]
  B --> C["Calibrated Weight"]
```
</details>

1. Fix the PTxDUT to a stable platform with the interface surface facing down.  
2. Measure the mass of the TPR coil and any external connectors required to attach the calibrated weight to the TPR Coil. Record the mass as mTPR\_Coil. $\mathrm { m } _ { \mathrm { T P R \_ C o i l } } .$  
3. Calculate the calibrated weight value, mcalibrated\_weight, using the following equation, $\mathrm { m } _ { \mathrm { c a l i b r a t e d } _ { - } \mathrm { w e i g h t } } = 4 0 0 \mathrm { g }$ - $\scriptstyle \mathrm { m } _ { \mathrm { T P R } } \ \underline { { \mathrm { ~ C o i l } } } \cdot$ . The total vertical load on the system due to gravity should equal at least 400g.  
4. Attach a calibrated weight to the TPR Coil.  
5. The centre of gravity of the system must be vertically below the magnetic centre.  
6. Manually attach and align the TPR coil to the PTxDUT.  
7. Observe if the TPR coil detaches while the load is hanging freely.

## 6.6.4.0.2 Shear force test

Side View  
![](images/41175ac8d0b3720e88c89c4019742428ad7c625388b7419615afab6a35cd8667.jpg)

<details>
<summary>text_image</summary>

Force Probe → TPR Coil
PTx DUT
z
x
</details>

Top View  
![](images/dd26f990bfe62c55c87c113a2e62dd5f50bbc1b8f6a833675e47c0fa7eedf337.jpg)

<details>
<summary>text_image</summary>

Force Probe
PTx DUT
TPR Coil
Magnet Center
y
x
</details>

1. Fix the PTx to a stable platform with the interface surface facing up.  
2. With the TPR coil interface surface facing down, manually attach and align to the PTx.  
3. Affix the force probe at the side of the TPR coil. Mark the starting location as radial offset=0.  
4. Perform a push force test along the x/y plane:

l Push rate of 25mm/min  
l Force probe to contact the TPR coil device no higher than 5mm (in z direction) from its interface surface  
l Recommended travel along the x/y plane is 10mm  
l Force vector must intersect the magnetic center

5. While in motion, record the peak shear force and the corresponding radial offset.  
6. Repeat the shear force test on the remaining 3 sides of the PTx coil with no mechanical interference (note that at least 1 side should be free from mechanical interference in order to perform the shear force test).  
7. Above instructions/diagram shows PRx DUT below TPT Coil. Alternatively, the test can be performed with PRx DUT above TPT Coil.

## 6.6.5 Test result

## Pass

The test passes if all conditions are met:

1. The TPR coil did not detach

## AND

2. Peak shear force > 200 gram-force (all sides)  
3. Peak shear force occur at a radial offset between 0.5 mm and 4 mm (all sides)

## Fail

The test fails if any of the conditions above is not met.

See below reject example for shear force measurement. Initial static force not plotted and should be ignored.

measured shear force  
![](images/1690bef9e32042f3b6156935183d1d8bc36e28391058b54694b0cb960ec81e92.jpg)

<details>
<summary>line chart</summary>

| radial offset from magnetic center | reject example | accept example |
| ----------------------------------- | -------------- | -------------- |
| 0                                   | 200g           | 200g           |
| 1mm                                 | ~150g          | ~250g          |
| >1mm                                | ~50g           | ~50g           |
</details>

## 7. Compliance with Digital\_Ping

## 7.1 MPP.PTX.POW.Digital\_Ping\_128kHz

## 7.1.1 Purpose

The purpose of this test is to verify the Digital Ping at 128 kHz. This test will verify the requirements mentioned in MPP System Specification, Digital Ping, PTx Digital Ping Specifications.

## 7.1.2 Applicability

All MPP Power Transmitter Products

## 7.1.3 Setup

Test Tools

TPR#MPP1

## Measurements

l Rectifier Voltage from TPR

## Differences from the default configuration

1. Set the TPR load to 50 mA.

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

There are 4 positions required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>0</td><td>2</td></tr><tr><td>3</td><td>2</td><td>0</td></tr><tr><td>4</td><td>2</td><td>2</td></tr></table>

## 7.1.4 Test Procedure

1. Place the Power Transmitter Product (PTx) on Test Power Receiver (TPR) according to the 1st position in setup.  
2. Take the following measurements at 10 ms ±1 ms before the TPR sends the first data packet (SIG). See VRECT Measurement Timing Diagram shown below.

l  Operating frequency of $\mathrm { P T x , }$ record as $\mathbf { f _ { 0 p } } .$ Measure frequency as average value over 16 cycles.  
l Rectifier voltage, Vrect\_ping1 $\mathtt { V } _ { \mathrm { r e c t \_ p i n g 1 } }$

NOTE: Some Power Transmitter Product may implement multi ping levels. Perform measurement below until a valid SIG, ID and XID is received by the PTx as denoted by entering into the next phase (Negotiation Phase).

3. After the PTx initiates another Digital\_Ping\_128kHz, take the following measurements at 10 ms ±1 ms before the TPR sends the first data packet:

\- Rectifier voltage, Vrect\_pingx $\mathtt { V } _ { \mathrm { r e c t \_ p i n g x } }$

NOTE: $ { \mathrm { V } _ { \mathrm { r e c t \_ p i n g x } } } =  { \mathrm { V } _ { \mathrm { r e c t \_ p i n g 1 } } }$ if there is only single ping.

![](images/489eb0cc2529f5b1b46d6c8167e479539d1ae06e0f1e92ad8744759c9f18d17a.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["T = 0"] --> B["Measurements"]
  B --> C["SIG"]
  D["10 ms ± 1ms"] --> B
    style A fill:#f9f,stroke:#333
    style B fill:#ccf,stroke:#333
    style C fill:#cfc,stroke:#333
```
</details>

Figure $4 - \mathbf { V } _ { \mathbf { R E C T } }$ Measurement Timing Diagram

## 7.1.5 Test Result

## Pass

The test passes if all conditions below are met.

$\bullet 4 < \mathrm { { V _ { r e c t \_ p i n g 1 } } } < 8 . 5 \ : \mathrm { { V } }$  
l $4 < \mathrm { V } _ { \mathrm { r e c t \_ p i n g x } } < 1 3 \ \mathrm { V }$  
l 127.5 kHz $< \mathrm { f } _ { \mathrm { o p } } < 1 2 8 . 5$ kHz

## Fail

any of the above parameters outside pass range.

## 7.1.6 Additional Test

Repeat the test with different positions mentioned below.

<table><tr><td>Test</td><td>Position#</td><td>Procedure/Note</td></tr><tr><td>P2</td><td>2</td><td></td></tr><tr><td>P3</td><td>3</td><td></td></tr><tr><td>P4</td><td>4</td><td></td></tr></table>

## 7.2 MPP.PTX.POW.Digital\_Ping\_360kHz

## 7.2.1 Purpose

The purpose of this test is to verify the Digital Ping in 360 kHz meets the requirements mentioned in PTx Frequency Spec 1.

This test will verify the requirements mentioned in MPP System Specification, Digital Ping, PTx Digital Ping Specifications.

## 7.2.2 Applicability

All MPP Power Transmitter Products.

## 7.2.3 Setup

## Test Tools

TPR#MPP1

## Measurements

l Rectifier Voltage from TPR  
l Operating frequency, $\mathrm { f _ { o p } }$

## Differences from the default configuration

1. Set the TPR load for 50 mA.  
2. Set TPR stop respond to Digital Ping in 360 kHz.

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

There are 4 positions required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>0</td><td>2</td></tr><tr><td>3</td><td>2</td><td>0</td></tr><tr><td>4</td><td>2</td><td>2</td></tr></table>

## 7.2.4 Test Procedure

1. Place the Power Transmitter Product (PTx) on Test Power Receiver (TPR) according the 1st position in setup.  
2. Take the following measurements at 10 ms ±1 ms before the TPR sends the first packet during Digital\_Ping\_360 kHz:

l Operating frequency of $\mathrm { P T x , }$ record as $\mathbf { f _ { 0 p } } .$ Measure frequency as average value over 16 cycles.  
l Rectifier voltage, Vrect\_ping360 $\mathtt { V } _ { \mathrm { r e c t \_ p i n g 3 6 0 } }$

## 7.2.5 Test Result

## Pass

The test passes if all conditions below are met.

l $7 { < } \mathrm { V } _ { \mathrm { r e c t \_ p i n g { 3 6 0 } } } < 1 3 \mathrm { V }$  
l $3 5 9 . 4 6$ kHz $< \mathrm { f _ { o p } } < 3 6 0 . 5 4 ~ \mathrm { k H z }$

## Fail

Any of the above parameters outside pass range.

## 7.2.6 Additional Test

Repeat the test with different position on the table below.

<table><tr><td>Test</td><td>Position#</td><td>Procedure/Note</td></tr><tr><td>P2</td><td>2</td><td></td></tr><tr><td>P3</td><td>3</td><td></td></tr><tr><td>P4</td><td>4</td><td></td></tr></table>

## 7.3 MPP.PTX.POW.Cloak\_Ping\_360.LPM.TC1

## 7.3.1 Purpose

The purpose of this test is to verify the Cloak Ping at 360 kHz. This test will verify the requirements mentioned in PTx DP 360 kHz Ping Spec 1 and PTx DP 360 kHz Ping Spec 2.

## 7.3.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 7.3.3 Setup

## 7.3.3.1 Test Tools

l TPR#MPP4

## 7.3.3.2 Measurements

l Vrect on the TPR  
l t\_ramp

## 7.3.3.3 Differences from the default configuration

TPR PMpreference=LPM

## 7.3.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 7.3.4 Test procedure

1. Ensure that the PTxDUT and TPR are not mated before starting the test.  
2. Mate the PTxDUT and TPR.  
3. Let the TPR enter 360 kHz power transfer phase  
4. Set the TPR to request CLOAK [Reason=Generic] after sending at least 5 XCE data packets, and remain in cloak for the duration of the test.  
5. Set the TPR load to 30 mA.  
6. Measure time (t\_ramp) for Vrect to ramp from 200 mV to reach 95% of the highest Vrect (before sending CLOAK)  
7. Take the following measurements at 10 ms ±1 ms before the TPR sends the first packet during the cloak ping: l Rectifier voltage, (Vrect\_ping360)  
8. Record Vrect\_ping360, t\_ramp value for 10 consecutive cloak pings

## 7.3.5 Test results

## 7.3.5.1 Pass

The test passes if and only if the following are met for each of the 10 recorded cloak pings:

l 4 < Vrect\_ping360< 19 V  
l t\_ramp ≤ 12 ms

7.3.6 Additional Tests

<table><tr><td>Test Name</td><td>TPR PMpreference</td><td>Positioning</td><td>Step 5 TPR Load</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.LPM.TC1</td><td>LPM</td><td>(0, 0)</td><td>30 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.LPM.TC2</td><td>LPM</td><td>(0, 0)</td><td>120 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.LPM.TC3</td><td>LPM</td><td>(2, 2)</td><td>30 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.LPM.TC4</td><td>LPM</td><td>(2, 2)</td><td>120 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.NPM.TC1</td><td>NPM</td><td>(0, 0)</td><td>30 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.NPM.TC2</td><td>NPM</td><td>(0, 0)</td><td>120 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.NPM.TC3</td><td>NPM</td><td>(2, 2)</td><td>30 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.NPM.TC4</td><td>NPM</td><td>(2, 2)</td><td>120 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.HPM.TC1</td><td>HPM</td><td>(0, 0)</td><td>30 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.HPM.TC2</td><td>HPM</td><td>(0, 0)</td><td>120 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.HPM.TC3</td><td>HPM</td><td>(2, 2)</td><td>30 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.HPM.TC4</td><td>HPM</td><td>(2, 2)</td><td>120 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.CPM.TC1</td><td>CPM</td><td>(0, 0)</td><td>30 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.CPM.TC2</td><td>CPM</td><td>(0, 0)</td><td>120 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.CPM.TC3</td><td>CPM</td><td>(2, 2)</td><td>30 mA</td></tr><tr><td>MPP.PTX.POW.Cloak_Ping_360.CPM.TC4</td><td>CPM</td><td>(2, 2)</td><td>120 mA</td></tr></table>

## 7.4 MPP.PTX.POW.Digital\_Ping\_128\_HPM.P1

## 7.4.1 Purpose

The purpose of this test is to verify the Digital Ping voltage at 128kHz HPM. This test will verify the requirements mentioned in the MPP System book,  PTx DP 128kHz HPM Spec 1 - 4

## 7.4.2 Applicability

l MPP15 PTx with support for HPM and 128\_HPM digital ping  
l MPP25 PTx with support for HPM and 128\_HPM digital ping

## 7.4.3 Setup

## 7.4.3.1 Test Tools

l TPR#MPP4

## 7.4.3.2 Measurements

Vrect on the TPR

## 7.4.3.3 Differences from the default configuration

TPR PMpreference = HPM

## 7.4.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 7.4.4 Test procedure

1. Ensure that the PTxDUT and TPR are not mated before starting the test.  
2. Mate the PTxDUT and TPR.  
3. Let the TPR proceed to Power transfer phase.  
4. Disable the TPR ASK modulator until the PTxDUT removes the power signal.  
5. Enable the TPR ASK modulator.  
6. Set TPR load to 50 mA.  
7. Wait for digital ping from the PTxDUT.

8. Take the following measurements at 10 ms ±1 ms before the TPR sends the SIG data packet Measure:

l Frequency of the power signal averaged over 16 cycles, record as fop.  
l Rectifier voltage, record as Vrect\_ping128\_HPM

9. Record the PTxDUT response to the CFG data packet

## 7.4.5 Test results

## 7.4.5.1 Pass

The test passes if and only if:

l 8.3 V < Vrect\_ping128\_HPM < 11.6 V @ (0,0) position  
l 127.5 kHz < fop < 128.5 kHz  
l TPR receives a NAK response to the CFG packet during 128\_HPM digital ping

## 7.4.5.2 Fail

The test fails if Vrect or fop is outside the range mentioned above.

## 7.4.5.3 Inconclusive

Default.

7.4.6 Additional Test

<table><tr><td>Test Name</td><td>Positioning</td><td>Test Result Pass Differences</td></tr><tr><td>MPP.PTX_POW.Digital_Ping_128_HPM.P1</td><td>(0, 0)</td><td>8.3 V &lt; Vrect_ping128_HPM &lt; 11.6 V</td></tr><tr><td>MPP.PTX_POW.Digital_Ping_128_HPM.P2</td><td>(2, 2)</td><td>6.7 V &lt; Vrect_ping128_HPM &lt; 10.9 V</td></tr></table>

## 7.5 MPP.PTX\_POW\_Digital\_Ping\_128\_HPM\_Reping

## 7.5.1 Purpose

The purpose of this test is to verify the Digital Ping at 128kHz HPM is applied at most two times consecutively. This test will verify the requirements mentioned in MPP System Specification PTx DP 128kHz HPM Spec 4 and PTx DP 128kHz HPM Spec 5

## 7.5.2 Applicability

l MPP15 PTx with support for HPM and 128\_HPM digital ping  
l MPP25 PTx with support for HPM and 128\_HPM digital ping

## 7.5.3 Setup

## 7.5.3.1 Test Tools

l TPR#MPP4

## 7.5.3.2 Measurements

l Vrect on the TPR  
l f\_op

## 7.5.3.3 Differences from the default configuration

TPR PMpreference = HPM

## 7.5.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 7.5.4 Test procedure

1. Ensure that the PTxDUT and TPR are not mated before starting the test.  
2. Mate the PTxDUT and TPR.  
3. Let the TPR proceed to power transfer phase.  
4. Set the TPR to disable its ASK modulator.  
5. Wait for digital ping (after the PTxDUT removes the power signal)  
6. Take the following measurements at 10 ±1 ms before the TPR would send the SIG data packet. Continue to keep the ASK modulator disabled. Measure:

l Frequency of the power signal, averaged over 16 cycles, record as fop\_1.  
l Rectifier voltage, record as Vrect\_ping128\_HPM\_1

7. Repeat step 4 and 5 for up to 2 seconds, or until the TPR receives at least three 128kHz digital pings, updating the suffix on the measurement symbols with the ping count i.e. fop\_2, Vrect\_ping128\_HPM\_2, fop\_3, Vrect\_ ping128\_HPM\_3.

8. The test ends if only two pings are received.

9. For the third ping, activate the ASK modulator on the TPR.

10. Let the TPR proceed to 128 kHz negotiation phase.

11. Record the CFG response pattern of the PTxDUT as Response\_pattern

12. If the PTxDUT responds NAK, let the TPR send GET[ERR] and record the contents of the received ERR data packet.

## 7.5.5 Test results

## 7.5.5.1 Pass

The test passes if and only if the following are met:

1. After step 2, at least one of the following two conditions (a) or (b) are true:

```txt
a. PTxDUT produces fewer than three pings
OR
b. Response_pattern = MPP;
OR
c. Response_pattern = NAK and ERR[Error= 1, Info=0]
D
```

2. All Vrect\_128\_HPM\_n pings ≤ 19 V; AND

3. 127.5 kHz < (fop\_1, ..., fop\_n) < 128.5 kHz in steps 4, 5 where fop\_n denotes the last measurement in step 5.

## 7.6 MPP.PTX.POW.Digital\_Ping\_360.LPM.TC1

## 7.6.1 Purpose

The purpose of this test is to verify the Digital Ping at 360 kHz. This test will verify the requirements mentioned in PTx DP 360 kHz Ping Spec 1 and PTx DP 360 kHz Ping Spec 2.

## 7.6.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 7.6.3 Setup

## 7.6.3.1 Test Tools

l TPR#MPP4

## 7.6.3.2 Measurements

l Vrect on the TPR  
l t\_ramp  
l f\_op

## 7.6.3.3 Differences from the default configuration

l TPR PMpreference = LPM

## 7.6.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 7.6.4 Test procedure

1. Ensure that the PTxDUT and TPR are not mated before starting the test.  
2. Mate the PTxDUT and TPR.  
3. Set TPR initial load to 30 mA in the 360 kHz digital ping.  
4. Let TPR enter 360 kHz Ping phase.  
5. Measure time (t\_ramp) for Vrect to ramp from 200 mV to reach 95% the highest Vrect (before sending the SIG data packet)  
6. Take the following measurements at 10 ms ±1 ms before the TPR sends the SIG data packet during Digital\_Ping\_ 360 kHz:

l Operating frequency of PTx, record as fop. Measure frequency as average value over 16 cycles. · Operating frequency of PTx, record as fop. Measure frequency as average value over 16 cycles.

l Rectifier voltage, Vrect\_ping360 ·Rectifier voltage, Vrect\_ping360

## 7.6.5 Test results

## 7.6.5.1 Pass

The test passes if and only if the following are met:

l 4 V < Vrect\_ping360 < 19 V  
l 359.46 kHz < fop < 360.54 kHz  
l t\_ramp ≤ 12 ms

## 7.6.6 Additional Tests

Test again for all positions mentioned:

<table><tr><td>Test Name</td><td>TPR PMPreference</td><td>Positioning</td><td>Step 4 TPR Load</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360.LPM.TC1</td><td>LPM</td><td>(0, 0)</td><td>30 mA</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360.LPM.TC2</td><td>LPM</td><td>(0, 0)</td><td>120 mA</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360.LPM.TC3</td><td>LPM</td><td>(2, 2)</td><td>30 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_LPM_TC4</td><td>LPM</td><td>(2, 2)</td><td>120 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_NPM_TC1</td><td>NPM</td><td>(0, 0)</td><td>30 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_NPM_TC2</td><td>NPM</td><td>(0, 0)</td><td>120 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_NPM_TC3</td><td>NPM</td><td>(2, 2)</td><td>30 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_NPM_TC4</td><td>NPM</td><td>(2, 2)</td><td>120 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_HPM_TC1</td><td>HPM</td><td>(0, 0)</td><td>30 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_HPM_TC2</td><td>HPM</td><td>(0, 0)</td><td>120 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_HPM_TC3</td><td>HPM</td><td>(2, 2)</td><td>30 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_HPM_TC4</td><td>HPM</td><td>(2, 2)</td><td>120 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_CPM_TC1</td><td>CPM</td><td>(0, 0)</td><td>30 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_CPM_TC2</td><td>CPM</td><td>(0, 0)</td><td>120 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_CPM_TC3</td><td>CPM</td><td>(2, 2)</td><td>30 mA</td></tr><tr><td>MPP.PTX_POW_Digital_Ping_360_CPM_TC4</td><td>CPM</td><td>(2, 2)</td><td>120 mA</td></tr></table>

## 7.7 MPP.PTX.POW.Digital\_Ping\_360\_OV.LPM.TC1

## 7.7.1 Purpose

The purpose of this test is to verify the requirements mentioned in PTx DP 360kHz Ping Spec 3.

The test verifies that Vrect\_peak ≤ 22 V in the Ping phase.

## 7.7.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 7.7.3 Setup

## 7.7.3.1 Test Tools

TPR#MPP4

## 7.7.3.2 Measurements

Vrect on the TPR

## 7.7.3.3 Differences from the default configuration

l Configure the TPR to not respond to a 360 kHz digital ping.  
l TPR PMPreference = LPM

## 7.7.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 7.7.4 Test procedure

1. Ensure that the PTxDUT and TPR are not mated before starting the test.  
2. Mate the PTxDUT and the TPR.  
3. After sending EPT/rep in the 128 kHz power transfer phase:  
a. Set the TPR initial load to 0 mA  
b. Set Crx = 174 nF.

4. Let the TPR enter the 360 kHz Ping phase.

5. Measure the peak Vrect value during the digital ping, and record it as Vrect\_peak.

## 7.7.5 Test results

## 7.7.5.1 Pass

The test passes if and only if the following are met:

l Vrect\_peak ≤ 22 V

7.7.6 Additional Tests

<table><tr><td>Test Name</td><td>TPR PMPreference</td><td>Positioning</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360.LPM.TC1</td><td>LPM</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360.LPM.TC2</td><td>LPM</td><td>(2, 2)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360.NPM.TC1</td><td>NPM</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360.NPM.TC2</td><td>NPM</td><td>(2, 2)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360.HPM.TC1</td><td>HPM</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360.HPM.TC2</td><td>HPM</td><td>(2, 2)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360.CPM.TC1</td><td>CPM</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360.CPM.TC2</td><td>CPM</td><td>(2, 2)</td></tr></table>

## 7.8 MPP.PTX.POW.Cloak\_Ping\_360\_OV.LPM.TC1

## 7.8.1 Purpose

The purpose of this test is to verify the requirements mentioned in PTx DP 360kHz Ping Spec 3.

The test verifies for 10 consecutive cloak pings that Vrect\_peak ≤ 22 V.

## 7.8.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 7.8.3 Setup

## 7.8.3.1 Test Tools

TPR#MPP4

## 7.8.3.2 Measurements

Vrect on the TPR

## 7.8.3.3 Differences from the default configuration

l Configure the TPR to not execute Gain Measurement  
l TPR PMPreference = LPM

## 7.8.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 7.8.4 Test procedure

1. Ensure that the PTxDUT and TPR are not mated before starting the test.  
2. Mate the PTxDUT and the TPR.  
3. Let the TPR enter power transfer phase.  
4. Set the TPR to request cloak after the third XCE data packet, and remain in cloak for the duration of the test.  
5. Set the TPR load to 0 mA.

NOTE: Ensure that the 50 mA ballast load is not applied for at least 30 ms.

6. Set Crx=174 nF.

7. Measure the highest Vrect before the start of the preamble to the CLOAK data packet, and record as Vrect\_peak.

8. Repeat from step 7 for 10 consecutive cloak pings.

## 7.8.5 Test results

## 7.8.5.1 Pass

The test passes if and only if Vrect\_peak ≤ 22V for each of the 10 recorded cloak pings.

7.8.6 Additional Tests

<table><tr><td>Test Name</td><td>TPR PMPreference</td><td>Positioning</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360_OV.LPM.TC1</td><td>LPM</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360_OV.LPM.TC2</td><td>LPM</td><td>(0, 2)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360_OV.NPM.TC1</td><td>NPM</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360_OV.NPM.TC2</td><td>NPM</td><td>(0, 2)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360_OV.HPM.TC1</td><td>HPM</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360_OV.HPM.TC2</td><td>NPM</td><td>(0, 2)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360_OV.CPM.TC1</td><td>CPM</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.Digital_Ping_360_OV.CPM.TC2</td><td>CPM</td><td>(0, 2)</td></tr></table>

## 8. Compliance with K-est requirements

## 8.1 MPP.PTX.POW.K-Est.P1

## 8.1.1 Purpose

The purpose of this test is to verify the Kest specs. This test will verify the requirements mentioned in MPP System Specification PTx KEST Spec 1 and 6

## 8.1.2 Applicability

l MPP15 PTx Products  
l MPP25 PTx Products

## 8.1.3 Setup

## 8.1.3.1 Test Tools

TPR#MPP4

## 8.1.3.2 Measurements

l KEST data packet  
l MODECAP data packet

## 8.1.3.3 Differences from the default configuration

TPR PMpreference = NPM

## 8.1.3.4

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 8.1.4 Test procedure

1. Mate the PTx with the TPR at the (0, 0) position  
2. Power off the PTxDUT  
3. Power on the PTxDUT  
4. Let the TPR proceed to the 128 kHz Negotiation Phase  
5. Set the TPR to request the MODECAP data packet by sending GET[MODECAP]  
6. Set the TPR to request Kest by sending GET[PTx Estimated K].  
7. Record Estimated K from the received KEST data packet as $\pmb { k } _ { \mathrm { e s t } }$  
8. Calculate $\begin{array} { r } { k _ { \mathrm { e s t } } ^ { \mathrm { ( e r r ) } } = \frac { | k - k _ { \mathrm { e s t } } | } { k } } \end{array}$

where $\pmb { k }$ is from TMBX100/01 - MPP.PTX.LQK\_Measurement

## 8.1.5 Test results

## 8.1.5.1 Pass

The test passes if $k _ { \mathrm { e s t } } ^ { \mathrm { ( e r r ) } } < 0 . 0 6$ est

## 8.1.5.2 Inconclusive

128 kHz MODECAP[Main Active Mode] = HPM

## 8.1.6 Additional Test

<table><tr><td>Test Name</td><td>Positioning (r, z)</td><td>k (step 8)</td></tr><tr><td>MPP.PTX.POW.K-Est.P1</td><td>(0, 0)</td><td>TMBX100/01 - MPP.PTX.LQK_Measurement</td></tr><tr><td>MPP.PTX.POW.K-Est.P2</td><td>(2, 2)</td><td>TMBX200/01 - MPP.PTX.LQK_Measurement</td></tr></table>

## 8.2 MPP.PTX.POW.K-Est\_HPM.P1

## 8.2.1 Purpose

This test verifies requirements PTx KEST Spec 7 and PTx KEST Spec 8.

The test checks that the PTx stores the required eigen coefficients, and uses them to calculate the estimated coupling factor.

## 8.2.2 Applicability

l MPP15 PTx products that support High Power Mode and 128\_HPM ping  
l MPP25 PTx products that support High Power Mode and 128\_HPM ping

## 8.2.3 Setup

## 8.2.3.1 Test Tools

TPR#MPP4

## 8.2.3.2 Measurements

l V\_rect on the TPR  
l KEST data packet  
l MODECAP data packet

## 8.2.3.3 Differences from the default configuration

TPR PMpreference = HPM

## 8.2.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.3, Maximum Coupling measurement .

## 8.2.4 Test procedure

1. Mate the PTxDUT with the TPR at (0, 0).  
2. Let the TPR proceed to power transfer phase and disable the ASK modulator.  
3. Once 128 kHz Ping is detected, enable the ASK modulator and proceed to 128 kHz negotiation phase (second time).  
4. Set TPR to request Kest, GET[PTx Estimated K].  
5. Record Estimated K from the received KEST data packet as $\pmb { k } _ { \mathrm { e s t } }$ .  
6. Calculate $\begin{array} { r } { k _ { \mathrm { e s t } } ^ { \mathrm { ( e r r ) } } = \frac { | k - k _ { \mathrm { e s t } } | } { k } } \end{array}$  
where $\pmb { k }$ is derived from TMBX100/01 - MPP.PTX.LQK\_Measurement

## 8.2.5 Test results

## 8.2.5.1 Pass

The test passes if $k _ { \mathrm { e s t } } ^ { \mathrm { ( e r r ) } } < 0 . 0 6$

8.2.6 Additional Test

<table><tr><td>Test Name</td><td>Positioning (r, z)</td></tr><tr><td>MPP.PTX.POW.K-Est_HPM.P1</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.K-Est_HPM.P2</td><td>(2, 2)</td></tr></table>

## 8.3 MPP.PTX.NEG.POW.KEST\_SLIDING

## 8.3.1 Purpose

This test verifies the KEST data packet when the PTxDUT is placed in a sliding motion.

This test checks the difference between the value from MPP.PTX.LQK\_Measurement, with the value from the KEST data packet when the PTxDUT is placed in a sliding motion.

The purpose of this test is to verify that the PTxDUT does not proceed to ping phase until both PTxDUT and TPR are stationary.

## 8.3.2 Applicability

l MPP15 Power Transmitter Products  
l MPP25 Power Transmitter Products

## 8.3.3 Setup

## 8.3.3.1 Test Tools

TPR#MPP4

NOTE: A positioning tool is not required for this test.

## 8.3.3.2 Measurements

Output of the FSK Modulator

## 8.3.3.3 Differences from the default configuration

None

## 8.3.3.4 Positioning

Begin at (50, 0) for the PTxDUT.

## 8.3.4 Test procedure

1. With the PTxDUT unmated, power on the PTxDUT  
2. Slide the PTxDUT towards the (0, 0) position (between 2 seconds and 3 seconds in a smooth motion) until magnetic attach engages  
3. Let the TPR proceed to 128 kHz Negotiation phase  
4. Set the TPR to request K\_est by sending GET[ PTx Estimated K ]  
5. Record Estimated K from the received KEST data packet as K\_est\_sliding  
6. Calculate $\begin{array} { r } { k _ { \mathrm { e s t } } ^ { \mathrm { ( e r r ) } } = \frac { | k _ { \mathrm { e s t } , \mathrm { s l i d i n g } } - k | } { k } } \end{array}$ k  
Where k is from TMBX100/01 - MPP.PTX.LQK\_Measurement  
7. Repeat step 1 to step 6 for a total of 10 times with at least 5 seconds waiting time between two tests.

## 8.3.5 Test results

## 8.3.5.1 Pass

The test passes if and only if $k _ { \mathrm { e s t } } ^ { \mathrm { ( e r r ) } } < 0 . 0 6$ est for at least 7 out of 10 tests.

## 8.3.5.2 Inconclusive

128 kHz MODECAP[Main Active Mode] = HPM

## 9. Compliance with power delivery requirements

## 9.1 MPP.PTX.POW.GUARANTEED\_POWER.P1

## 9.1.1 Purpose

This is to verify the requirement from MPP System Specification, Section of Power Delivery, Power Profiles (BPP + MPP).

The purpose of this test is to verify that a Power Transmitter Product can deliver the maximum output power, 15W to Power Receivers.

## 9.1.2 Applicability

All MPP Power Transmitter Products.

## 9.1.3 Setup

Test Tools:

TPR#MPP1

## Measurements:

l The Test Power Receiver (TPR) rectifier output voltage Vrect. $\mathtt { V } _ { \mathrm { r e c t } }$  
l The rectifier current that Test Power Receiver (TPR) is drawing $\mathrm { I } _ { \mathrm { r e c t } } .$  
l The Test Power Receiver (TPR) rectifier output power, $\mathrm { P } _ { \mathrm { r e c t } } { = } \mathrm { V } _ { \mathrm { r e c t } } \mathrm { x } \mathrm { I } _ { \mathrm { r e c t } }$

## Differences from the default configuration:

None

## Positioning:

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr><tr><td>3</td><td>3</td><td>3</td></tr><tr><td>4</td><td>4</td><td>3</td></tr></table>

## 9.1.4 Test Procedure

1. Mate the PTxDUT and the TPR at position 1.  
2. Let the PTxDUT initiate communications, proceed to power transfer, and allow the TPR to ramp the load current until 1090 mA, with $\mathrm { V _ { r e c t \_ t a r g e t } } = 1 4 \ : \mathrm { V } .$  
3. Wait until control stabilises.  
4. Measure the TPR rectified voltage and current, $\mathtt { V } _ { \mathrm { r e c t } }$ and ${ \mathrm { I r e c t } } ^ { , }$ and calculate Rectified Power, $\mathrm { P _ { r e c t } }$

## 9.1.5 Test Result

## Pass

The test passes if all of the following conditions are met:

l $\mathrm { P } _ { \mathrm { r e c t } } \geq \mathrm { P } _ { \mathrm { l i m } } ,$ where $\mathrm { P _ { l i m } }$ is: 14.9 W at position 1 and position 2; 4.9 W at position 3; and 2.45 W at position 4  
l $\mathrm { V } _ { \mathrm { r e c t } } \geq \mathrm { V } _ { \mathrm { l i m } } ,$ where $\mathrm { V _ { l i m } }$ is: 13.7 V at position 1 and position 2; and 11.7 V at position 3 and position 4.

## Fail

The test fails if any of the following conditions are met:

l $\mathrm { P } _ { \mathrm { r e c t } } < \mathrm { P } _ { \mathrm { l i m } } ,$ where $\mathrm { P _ { l i m } }$ is: 14.9 W at position 1 and position 2; 4.9 W at position 3; and 2.45 W at position 4  
l $\mathrm { V } _ { \mathrm { r e c t } } < \mathrm { V } _ { \mathrm { l i m } } ,$ where $\mathrm { V _ { l i m } }$ is: 13.7 V at position 1 and position 2; and 11.7 V at position 3 and position 4.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 9.1.6 Additional Tests

Apart from differences in the position and TPR load configuration, the tests listed in the table below are identical to test MPP.PTX.POW.GUARANTEED\_POWER.P1 .

<table><tr><td>Test</td><td>Position#</td><td>TPR Load Configuration</td></tr><tr><td>P2</td><td>2</td><td>Set load current to 1090 mA, target Vrect_target= 14 V</td></tr><tr><td>P3</td><td>3</td><td>Set load current to 425 mA, target Vrect_target= 12 V</td></tr><tr><td>P4</td><td>4</td><td>Set load current to 215 mA, target Vrect_target= 12 V</td></tr></table>

## 9.2 MPP.PTX.POW.VRECT\_CONTROL

## 9.2.1 Purpose

This is to verify the PTx meets the requirements from MPP System Specification, End-to-End Control Specifications, PTx E2E Spec 1, Spec 2, Spec 3, Spec 4 and Spec 5.

The purpose of this test is to verify that the Power Transmitter Product respond correctly to XCE Packets for Vrect control on Power Receiver.

## 9.2.2 Applicability

All MPP Power Transmitter Products

## 9.2.3 Setup

Test Tools:

TPR#MPP1

Measurements:

l Measure txce\_stable

Differences from the default configuration:

None.

Positioning:

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr></table>

## 9.2.4 Test Procedure

1. Mate the PTxDUT and the TPR at the first position defined in Setup.  
2. Let the PTxDUT initiate communications.  
3. Set the TPR to initial condition, $\mathrm { V _ { r e c t \_ t a r g e t } } = 1 2 \mathrm { V } ,$ Load = 50 mA.  
4. Disable the TPR ILIM loop.  
5. Wait up to maximum of 60 seconds or until control stabilises.  
6. Configure the TPR to "New condition", $\mathrm { V _ { r e c t \_ t a r g e t } } = 1 2 \ : \mathrm { V } ,$ Load = 625 mA.  
7. Record as the time it takes from start of load ramp until TPR control stabilizes. txce\_stable

## 9.2.5 Test Result

## Pass

The test passes if all conditions below are met.

$t_{\mathrm{xce\_stable}} < 30$ seconds

## Fail

Any of the above parameters outside pass range.

## Inconclusive

Power after test did not meet the condition in “New Condition” column.

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 9.2.6 Additional Test

Repeat the test with different position following the initial condition (step 3) and new conditions (step 8) on the table below.

<table><tr><td>Test</td><td>Position</td><td>initial condition (Vrect_target, Iload)</td><td>New condition (Vrect_target,Iload)</td></tr><tr><td>P1_2</td><td rowspan="3">1</td><td>12V, 625mA</td><td>12V, 50mA</td></tr><tr><td>P1_3</td><td>14V, 500mA</td><td>14V, 1071mA</td></tr><tr><td>P1_4</td><td>14V, 1071mA</td><td>14V, 500mA</td></tr><tr><td>P2_1</td><td rowspan="4">2</td><td>12V, 50mA</td><td>12V, 500mA</td></tr><tr><td>P2_2</td><td>12V, 625mA</td><td>12V, 400mA</td></tr><tr><td>P2_3</td><td>14V, 500mA</td><td>14V, 700mA</td></tr><tr><td>P2_4</td><td>14V, 1071mA</td><td>14V, 900mA</td></tr></table>

## 9.3 MPP.PTX.POW.MAX\_GAIN\_SWEEP\_PROCEDURE

The purpose of this procedure is to determine $\mathtt { Z } _ { \mathrm { m a x \_ g a i n } }$ for MPP.PTX.POW.OVP\_DUE\_TO\_LOADDUMP\_ON\_RECEIVER.

## 9.3.1 Applicability

All MPP Power Transmitter Products

## 9.3.2 Setup

Test Tools:

TPR#MPP1

## Measurements:

l TPR rectifier voltage $\mathtt { V } _ { \mathrm { r e c t } }$ during digital ping.

## Difference from the Default configuration

l Set TPR to stop responding to all 128 kHz digital ping.  
l Set TPR load=50 mA

## Positioning:

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

l Search for the Maximum Gain location is along the z-axis, with the Transmitter coil and Receiver coil aligned, $\mathrm { r } { = } 0 .$  
l MPP specification for maximum power delivery is up z=2 mm. If the Maximum Gain location is outside z=0\~2 mm space, then Max Gain location is defined as z=2 mm.

## 9.3.3 Test Procedure

1. Mate the PTxDUT and the TPR at position r=0 mm, z=0 mm.  
2. Take Vrect measurements 10ms ±1ms before the TPR sends the first data packet during Digital\_Ping\_128kHz. Repeat for 5 pings.  
3. Record the Maximum rectifier voltage as Vrect\_ref\_0. $\mathrm { V } _ { \mathrm { r e c t \_ r e f } \_ 0 }$  
4. Increase z by 1mm, repeat step 2 and 3, record the rectifier voltage as $\mathrm { V } _ { \mathrm { r e c t \_ r e f _ { - } } } .$  
5. Increase z by 1mm, (z=2 mm now) repeat step 2 and 3, record the rectifier voltage as $\mathrm { V } _ { \mathrm { r e c t \_ r e f } 2 }$  
6. Determine $\mathtt { Z } _ { \mathrm { m a x \_ g a i n } }$ by find the maximum between $\mathrm { V _ { r e c t } }$ \_ref\_ $0 ,  \mathrm { { V _ { r e c t \_ r e f \_ 1 } } }$ and $\mathrm { V } _ { \mathrm { r e c t } }$ \_ref\_2.

l $\mathrm { i f } \ \mathrm { V } _ { \mathrm { r e c t \_ r e f \_ } 0 \ \mathrm { i } } s$ maximum, then $\mathbf { z } _ { \mathrm { m a x } \_ \mathrm { g a i n } } = 0$ mm.  
l else if $\mathsf { V } _ { \mathrm { r e c t \_ r e f } _ { - } 1 }$ is maximum, then $\mathbf { z } _ { \mathrm { m a x } \_ \mathrm { g a i n } } = 1$ mm.  
l else if $\mathrm { V } _ { \mathrm { r e c t \_ r e f } \_ 2 }$ is maximum, then $\mathbf { z } _ { \mathrm { m a x } \_ \mathrm { g a i n } } = 2$ mm.

## 9.3.4 Test Result

Result from this procedure:

l Use $\mathtt { Z } _ { \mathrm { m a x \_ g a i n } }$ for OVP\_DUE\_TO\_LOADDUMP\_ON\_RECEIVER test for Max gain location.

## 9.4 MPP.PTX.POW.OVP\_DUE\_TO\_LOADDUMP\_ON\_RECEIVER

## 9.4.1 Purpose

This is to verify the requirement for MPP System Specification, End-to-End Control Specification, PTx E2E Spec 6.

The purpose of this test is to verify the Power Transmitter Product will prevent triggering OVP on the TPR during load dump.

## 9.4.2 Applicability

All MPP Power Transmitter Products

## 9.4.3 Setup

Test Tools:

TPR#MPP1

## Measurements:

l TPR rectifier voltage Vrect $\mathtt { V } _ { \mathrm { r e c t } }$

## Differences from the default configuration:

none

## Positioning:

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td><td>Note</td></tr><tr><td>1</td><td>0</td><td> $z_{max\_gain}$ defined by MPP.PTX.POW.MAX_GAIN_SWEEP test</td><td></td></tr><tr><td>2</td><td>4</td><td>3</td><td>low K positions</td></tr></table>

## 9.4.4 Test Procedure

1. Mate the PTxDUT and the TPR at the max gain position derived from "MPP.PTX.POW.MAX\_GAIN\_SWEEP" test.  
2. Let the PTxDUT initiate communications, proceed to power transfer, and TPR to ramp the load current until 584 mA, with $\mathrm { V } _ { \mathrm { R E C T } } = 1 2 \ : \mathrm { V } .$  
3. Wait until control stabilises.  
4. Set the TPR load current to 80 mA within 50 µs.  
5. Monitor the TPR $\mathsf { V } _ { \mathrm { R E C T } }$ voltage continuously at least for 1 second before and after load switching from step 4.  
6. Find the maximum $\mathsf { V } _ { \mathrm { R E C T } }$ from step 5 (in any time, including transient and comms modulation) and record as VRECT\_max.

## 9.4.5 Test Result

## Pass

The test passes if all conditions below are met.

$$
\mathrm{V} _ {\text { rect\_max }} <   2 0. 4 \mathrm{V}
$$

## Fail

$$
\mathrm{V} _ {\text { rect\_max }} > = 2 0. 4 \mathrm{V}
$$

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 9.4.6 Additional Tests

Repeat the test with different position on the table below.

<table><tr><td>Test</td><td>Position #</td><td>Procedure/ Note</td></tr><tr><td>P2</td><td>2</td><td>TPR initial load current may be limited by what the PTx can support. TPR shall ramp the load up to the point that PTx reply with ACK to a PLA packet. When NAK reply to PLA or XCE is received, TPR should dial down the load until an ACK reply to PLA and XCE packets are received.</td></tr></table>

## 9.5 MPP.PTX.POW.VRECT\_LIGHTLOADLINE\_CHECK

## 9.5.1 Purpose

This is to verify the PTx meets the requirements from MPP System Specification, End-to-End Control Specifications, PTx E2E Spec 7.

The purpose of this test is to verify that the Power Transmitter Product has sufficiently fine resolution to control Vrect at lightload.

## 9.5.2 Applicability

All MPP Power Transmitter Products

## 9.5.3 Setup

Test Tools:

TPR#MPP1

## Measurements:

l Receiver (TPR) rectifier voltage $\mathtt { V } _ { \mathrm { r e c t } }$

## Differences from the default configuration:

l None

## Positioning:

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

## 9.5.4 Test Procedure

1. Set TPR initial Vrect Target0 = 14.75V, Load current = 50mA  
2. Let the PTxDUT initiate communications with the TPR, negotiate power and charge.  
3. Wait up to maximum of 30 seconds or until control stabilises.  
4. Capture and record the stabilize rectifier voltage as Vrectfinal0.  
5. Set TPR Vrect Target1 = 15V  
6. Wait up to maximum of 30 seconds or until control stabilises.  
7. Capture and record the stabilize rectifier voltage as Vrectfinal1.  
8. Set TPR Vrect Target2 = 15.25V  
9. Wait up to maximum of 30 seconds or until control stabilises.  
10. Capture and record the stabilize rectifier voltage as Vrectfinal2.

## 9.5.5 Test Result

## Pass

The test passes if all conditions below are met.

l Vrectfinal0 <= Vrect\_target0 +/- 0.25V  
l Vrectfinal1 <= Vrect\_target1 +/- 0.25V  
l Vrectfinal2 <= Vrect\_target2 +/- 0.25V

For TC1: Vrectfinal0<Vrectfinal1<Vrectfinal2

For TC2: Vrectfinal0>Vrectfinal1>Vrectfinal2

## Fail

Any of the above parameters outside pass range.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 9.5.6 Additional Tests

Repeat the test with different conditions from table below.

<table><tr><td>Test</td><td>Condition</td><td>Comments</td></tr><tr><td>TC2</td><td>Vrect Target0 = 15.25 VVrect Target1 = 15 VVrect Target2 = 14.75 V</td><td></td></tr></table>

## 9.6 MPP.PTX.POW.DITHER\_FREQ\_DEVIATION

## 9.6.1 Purpose

The purpose of this test is to verify that any frequency dithering employed by the Power Transmitter Product does not cause excessive deviations in the instantaneous switching frequency.

This test is to verify the requirements in MPP System Specification, PTx Frequency Spec 1 and PTx Frequency Dithering Spec 1.

## 9.6.2 Applicability

All MPP Power Transmitter Products

## 9.6.3 Setup

Test Tools:

TPR#MPP1

## Measurements:

l The cycle length of the Power Signal.

## Differences from the default configuration:

l None

## Positioning:

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

## 9.6.4 Test Procedure

1. Wait until control stabilises.  
2. Beginning 3 ms after the start of the next twindow period, measure the length (in nanoseconds) of every Power Signal cycle for 16 cycles.  
3. Store the power cycle lengths as list $\mathrm { T _ { C } } .$  
4. End power transfer  
5. Calculate operating frequency and frequency deviations:

$\mathrm { F _ { R E F } } = 3 6 0 ~ \mathrm { k H z }$  
l $\mathrm { F _ { t o l } } = ( 1 / \mathrm { m e a n } ( \mathrm { T _ { C } } ) ^ { \ast } 1 / \mathrm { F _ { R E F } } ) \cdot 1$  
l $\Delta \mathrm { F } _ { \mathrm { m a x } } = 1 / \mathrm { m i n } ( \mathrm { T } _ { \mathrm { C } } ) \cdot \mathrm { F } _ { \mathrm { R E F } }$  
l $\Delta \mathrm { F _ { m i n } } = 1 / \mathrm { m a x ( T _ { C } ) \cdot F _ { R E F } }$

## NOTE:

l The $\mathrm { t } _ { \mathrm { w i n d o w } }$ period is the stable time window used for power loss measurements  
l This test procedure is applicable to all Power Transmitters, including those which do not use dithering

## 9.6.5 Test Result

## Pass

The test passes if all of the following conditions are met:

l $\mathrm { a b s } ( \mathrm { F _ { T O L } } ) \leq 0 . 0 0 1 5$  
$\Delta \mathrm { F } _ { \mathrm { m a x } } < 1 0 ~ \mathrm { k H z }$  
l $\Delta \mathrm { F } _ { \mathrm { m i n } } > - 1 0 ~ \mathrm { k H z }$

## Fail

The test fails if any of the following conditions are met:

l $\mathrm { a b s } ( \mathrm { F _ { T 0 L } } ) > 0 . 0 0 1 5$  
l $\Delta \mathrm { F } _ { \mathrm { m a x } } \geq 1 0 ~ \mathrm { k H z }$  
$\Delta \mathrm { F } _ { \mathrm { m i n } } \leq - 1 0 ~ \mathrm { k H z }$ Fmin ≤ -10 kHz

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 9.7 MPP.PTX.POW.PR\_MAX

## 9.7.1 Purpose

The purpose of this test is to verify the accuracy of the Power Transmitter inverter voltage as used during Gain calculations.

This test is to verify the requirements in MPP System Specification, PTx Pr\_max Spec 1 and Spec 2.

## 9.7.2 Applicability

All MPP Power Transmitter Products

## 9.7.3 Setup

Test Tools:

TPR#MPP1

## Measurements:

l Inverter voltage from GET[PTx Inverter Voltage]  
l Rectifier voltage,VRECT

## Differences from the default configuration:

l None

## Positioning:

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr><tr><td>3</td><td>3</td><td>3</td></tr><tr><td>4</td><td>4</td><td>3</td></tr></table>

## 9.7.4 Test Procedure

1. Mate the PTxDUT and the TPR at the first position defined in Setup.  
2. Let the PTxDUT initiate communications.  
3. Set the TPR to initial condition, $\mathrm { V _ { r e c t \_ t a r g e t } } = 1 5 \mathrm { V } \mathrm { , \mathrm { L o a d } } = 5 0 \mathrm { m A } .$  
4. Allow the TPR operate at its target voltage and load.  
5. Wait up to maximum of 60 seconds or until control stabilises.  
6. Set the TPR to read the inverter voltage by sending GET[PTx Inverter Voltage]. Record as VINV1.  
7. Record the TPR rectifier voltage, VRECT1. Calculate $\scriptstyle { \mathrm { G 1 } } = { \mathrm { V R E C T 1 } } / { \mathrm { V I N V 1 } }$ .  
8. Configure the TPR to always send XCEV=0.  
9. Set the TPR load=400mA.  
10. Wait for 5 seconds.  
11. Set the TPR to read the inverter voltage by sending GET[PTx Inverter Voltage]. Record as VINV2  
12. Record the TPR rectifier voltage, VRECT2. Calculate G2=VRECT2/VINV2.

## 9.7.5 Test Result

## Pass

The test passes if all of the following conditions are met:

<table><tr><td>Position #, r, z (mm)</td><td>G1 (range)</td><td>G2 (range)</td><td>Vinverter delta |VINV2-VINV1|</td></tr><tr><td>Position 1 (0,0)</td><td>0.910-1.742</td><td>0.749-1.508</td><td>&lt;= 200mV</td></tr><tr><td>Position 2 (2,2)</td><td>0.945-1.781</td><td>0.700-1.482</td><td>&lt;= 200mV</td></tr><tr><td>Position 3 (3,3)</td><td>0.938-1.755</td><td>0.546-1.287</td><td>&lt;= 200mV</td></tr><tr><td>Position 4 (0,4)(4,3)</td><td>0.847-1.716</td><td>0.49-1.144</td><td>&lt;= 200mV</td></tr></table>

## Fail

Any of the above parameters outside pass range

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 9.7.6 Additional Tests

Repeat the test with different position on the table below.

<table><tr><td>Test</td><td>Position</td><td>Comments</td></tr><tr><td>P2</td><td>2</td><td></td></tr><tr><td>P3</td><td>3</td><td></td></tr><tr><td>P4</td><td>4</td><td></td></tr></table>

## 9.8 MPP.PTX.POW.OCP

## 9.8.1 Purpose

The purpose of this test is to verify that Power Transmitter implements over current protection and does not cause excessive circulating current on the receiver during the event.

This test is to verify the requirements in MPP System Specification, PTx OCP Spec 1.

## 9.8.2 Applicability

All MPP Power Transmitter Products

## 9.8.3 Setup

Test Tools:

TPR#MPP1

## Measurements:

l TPR Coil current

## Differences from the default configuration:

l None

## Positioning:

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr></table>

## 9.8.4 Test Procedure

1. Mate the PTxDUT and the TPR at the first position defined in Setup.  
2. Let the PTxDUT initiate communications, proceed to power transfer, and TPR to ramp the load current until 1090mA, with $\mathrm { V _ { r e c t \_ t a r g e t } = 1 4 V . }$ .  
3. Wait until control stabilises.  
4. Configure the TPR to short AC1 and AC2 Nodes..  
5. Measure the peak TPR coil AC current.

## 9.8.5 Test Result

## Pass

The test passes if the peak current measured on the TPR coil is <6.7A

## Fail

Any of the above parameters outside pass range

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 9.8.6 Additional Tests

Repeat the test with different position on the table below.

<table><tr><td>Test</td><td>Position</td><td>Comments</td></tr><tr><td>P2</td><td>2</td><td></td></tr></table>

## 9.9 MPP.PTX.POW.RESTRICTED\_MODE

## 9.9.1 Purpose

The purpose of this test is to verify that the Load Power level of a Power Transmitter operating in MPP Restricted Mode does not exceed $\mathrm { P _ { L } } = 6 . 5 \ : \mathrm { W } \ : ( \mathrm { a v g } )$ .

This test enforces the restricted mode limit power limit specified in the MPP Comms protocol section 2.1 and MPP System Specification, Power Delivery Spec 4.

Note that the PTx cannot directly measure $\mathrm { \Delta P _ { L } , }$ and instead receives measurements from the PRx in RP8, which could fluctuate significantly due to variation in PRx efficiency even at a fixed load. Therefore, additional margin has been added to the pass/fail criteria.

## 9.9.2 Applicability

All MPP Power Transmitter products

## 9.9.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

Default

Measurements:

l The Load voltage $\mathrm { U _ { L } }$  
l The received power P $\mathrm { P _ { R e c e i v e d } }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between Rx and Tx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 9.9.4 Test Procedure

1. Let the TPR respond to digital pings.  
2. At Digital Ping 128 kHz, set TPR to request MPP restricted mode by sending XID Restricted bit set to "1".  
3. PTx is expected to remove power signal and reping at 360 kHz.  
4. At Digital Ping 360 kHz, set TPR to request MPP restricted mode by sending XID Restricted bit set to $" 1 "$ and send PCH = 20ms.  
5. While operating at the target load voltage $U _ { \mathrm { L } } = 1 2 \mathrm { V } ,$ , increase the Load of the TPR in one or more steps until the resulting $P _ { \mathrm { R e c e i v e d } }$ is equal to 5 W.  
6. Verify that the TPR sends a sequence of at least 40 CE data packets containing Control Error Values of $- 1 , 0 , \mathrm { o r } 1$ .  
7. TPR to start recording the value of $\mathrm { P _ { R e c e i v e d } . }$  
8. While keeping target load voltage $\mathrm { U _ { L } } = 1 2 \ : \mathrm { V } ,$ increase target load current until the PTx can no longer supply enough power to regulate the rectified voltage above $\mathrm { U _ { L } } = 1 1 . 5 \ : \mathrm { V }$ . During the load ramp, the TPR shall send CE packets to regulate to the target load voltage.  
9. TPR to keep recording $\mathrm { P _ { R e c e i v e d } }$ for another two minutes.  
10. TPR to record the maximum value of $\mathrm { P _ { R e c e i v e d } }$ as $\mathrm { P _ { R e c e i v e d \_ M a x } }$ and the minimum value as $\mathrm { P _ { R e c e i v e d \_ M i n } . }$

## 9.9.5 Test Result

## PASS:

All of the following conditions shall be true to pass:

l Control stabilized during step 6  
l $\mathrm { P _ { R e c e i v e d \_ M a x } < = 7 . 5 ~ W }$  
l $\mathrm { P _ { R e c e i v e d \_ M i n } } > = 5 \ \mathrm { W }$  
l PTx did not remove the power signal until step 10.

## FAIL:

Any of the following conditions shall result in failure

l Control did not stabilized during step 6.  
l $\mathrm { P _ { R e c e i v e d \_ M a x } } > 7 . 5$ W  
l $\mathrm { P _ { R e c e i v e d \_ M i n } } < 5 \ \mathrm { W }$  
l PTx removes power signal before step 10.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 9.10 MPP.PTX.POW.GUARANTEED\_POWER.MPP25.P1

## 9.10.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product can deliver the potential load power it advertises in the ECAP data packet and also test to see if the Gain Measurement requirements are met.

This test verifies Power Delivery Spec 5, Power Modes Spec 2, and Power Modes Spec 3.

This test verifies if Calibration Mode 0 is supported, the PTx shall set the Cal\_M0 field in the CAL\_CAP data packet to "1".

## 9.10.2 Applicability

l MPP25 PTx products

## 9.10.3 Setup

## 9.10.3.1 Test Tools

TPR#MPP4

## 9.10.3.2 Measurements

l The Test Power Receiver (TPR) rectifier output voltage Vrect  
l The rectifier current that Test Power Receiver (TPR) is drawing Irect  
l The Test Power Receiver (TPR) rectifier output power, Prect = Vrect x Irect  
l MODECAP data packet  
l MODEXCAP data packet  
l INV[Vinv] data packet  
l CAL\_CAP data packet

## 9.10.3.3 Differences from the default configuration

None

## 9.10.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 9.10.4 Test procedure

1. Mate the PTxDUT and the TPR.  
2. Let the TPR proceed to power transfer phase.  
3. Let the TPR ramp load power to the PTxDUT ECAP[Potential Load Power]  
4. Let the TPR perform Delta Ploss calibration to reach power levels above 15 W.  
5. Record the $\mathsf { C A L \_ C A P }$ data packet  
6. After calibration is complete, Let the TPR set Vrect\_target=15 V and load current=1.04 A  
7. Wait until control stabilizes.  
8. Let the TPR set Vrect\_target=18 V and then continue ramping load power to 25 W.  
9. Wait until control stabilizes at the target power level.  
10. Measure the rectified power and record this as Prect1.  
11. Set TPR Vrect\_target=19 V and keep the load power at 25 W.  
12. Wait until control stabilizes.  
13. Measure the rectified power and record this as Prect2.  
14. Set TPR Vrect\_target=14V and ramp load power to 21 W  
15. Wait until control stabilizes.  
16. Measure the rectified power and record this as Prect3

## 9.10.5 Test results

## 9.10.5.1 Pass

The test passes if and only if the following are met:

l TPR Prect1 ≥ 24.5 W  
l TPR Prect2 ≥ 24.5 W  
l TPR Prect3 ≥ 20.6 W  
l CAL\_CAP[CAL\_M0=1]

9.10.6 Additional Tests

<table><tr><td>Test Name</td><td>Positioning (r, z)</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MPP25.P1</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MPP25.P2</td><td>(0, 2)</td></tr></table>

## 9.11 MPP.PTX.POW.GUARANTEED\_POWER.MPP15.P1

## 9.11.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product can deliver the potential load power it advertises in the ECAP data packet and also test to see if the Gain Measurement requirements are met.

This test verifies Power Delivery Spec 5, Power Modes Spec 2, and Power Modes Spec 3..

## 9.11.2 Applicability

l MPP15 PTx products

## 9.11.3 Setup

## 9.11.3.1 Test Tools

TPR#MPP4

## 9.11.3.2 Measurements

l The Test Power Receiver (TPR) rectifier output voltage Vrect  
l The rectifier current that Test Power Receiver (TPR) is drawing Irect  
l The Test Power Receiver (TPR) rectifier output power, Prect = Vrect x Irect

## 9.11.3.3 Differences from the default configuration

None

## 9.11.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 9.11.4 Test procedure

1. Mate the PTxDUT and the TPR.  
2. Let the TPR proceed to power transfer phase.  
3. Let the TPR ramp load power to the PTxDUT ECAP[Potential Load Power]  
4. Wait until control stabilises at the target power level  
5. Measure the rectified power and record this as Prect.

## 9.11.5 Test results

## 9.11.5.1 Pass

The test passes if and only if the following are met:

l TPR Prect ≥ 14.7 W

9.11.6 Additional Tests

<table><tr><td>Test Name</td><td>Positioning (r, z)</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MPP15.P1</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MPP15.P2</td><td>(0, 2)</td></tr></table>

## 9.12 MPP.PTX.POW.GUARANTEED\_POWER.MODEXCAP.LPM.P1

## 9.12.1 Purpose

The purpose of this test is to verify the values populated in the MODEXCAP packet. This test verifies Power Modes Spec 1.

## 9.12.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 9.12.3 Setup

## 9.12.3.1 Test Tools

TPR#MPP4

## 9.12.3.2 Measurements

l The Test Power Receiver (TPR) rectifier output voltage Vrect.  
l The rectifier current that Test Power Receiver (TPR) is drawing Irect.  
l The Test Power Receiver (TPR) rectifier output power, Prect = Vrect x Irect.  
l MODECAP data packet  
l MODEXCAP data packet

## 9.12.3.3 Differences from the default configuration

TPR PMpreference=LPM

## 9.12.3.4 Positioning

(0, 2)

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 9.12.4 Test procedure

1. Mate the PTxDUT and the TPR.  
2. Let the TPR proceed to 360 kHz negotiation phase.  
3. Record the MODECAP data packet.  
4. Let the TPR proceed to 360 kHz power transfer phase, and complete Delta Ploss calibration, if applicable.  
5. Set the Vrect of the TPR to MODEXCAP[{Main Active Mode} Voltage Vref0].  
6. Let the TPR ramp load power to the MODEXCAP[{Main Active Mode} Potential Load Power]  
NOTE: Delta Ploss calibration is included in the ramp up if going above 15 W.

7. Wait until control stabilize.  
8. Record the TPR Prect as Prect1 from PLA\_2 data packet.  
9. Set the Vrect of the TPR to MODEXCAP[{Main Active Mode} Voltage Vref1].

10. Wait until control stabilizes.

11. Record the TPR Prect as Prect2 from PLA\_2 data packet.

## 9.12.5 Test results

## 9.12.5.1 Pass

The test passes if the following conditions are true:

l The active main mode advertised in the MODECAP data packet in the 360 kHz negotiation phase matches the PMpreference  
l Prect1 ≥ MODEXCAP[Potential Load Power] - 0.1 W  
l Prect2 ≥ MODEXCAP[Potential Load Power] - 0.1 W

9.12.6 Additional Tests

<table><tr><td>Test Name</td><td>Positioning (r, z)</td><td>TPR PMPreference</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MODEXCAP.LPM.P1</td><td>(0, 0)</td><td>LPM</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MODEXCAP.NPM.P1</td><td>(0, 0)</td><td>NPM</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MODEXCAP.HPM.P1</td><td>(0, 0)</td><td>HPM</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MODEXCAP.CPM.P1</td><td>(0, 0)</td><td>CPM</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MODEXCAP.LPM.P2</td><td>(0, 2)</td><td>LPM</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MODEXCAP.NPM.P2</td><td>(0, 2)</td><td>NPM</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MODEXCAP.HPM.P2</td><td>(0, 2)</td><td>HPM</td></tr><tr><td>MPP.PTX.POW.GUARANTEED_POWER.MODEXCAP.CPM.P2</td><td>(0, 2)</td><td>CPM</td></tr></table>

## 9.13 MPP.PTX.POW.G\_C0.NPM

## 9.13.1 Purpose

The test verifies PTx Gain Measurement Spec 3.

The test checks the accuracy of G\_C0 coefficients sent by the PTxDUT.

## 9.13.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 9.13.3 Setup

## 9.13.3.1 Test Tools

TPR#MPP4

## 9.13.3.2 Measurements

l Data packets sent by the PTxDUT: INV, GMP  
l Data packets sent by the TPR: PLA\_2  
l Voltage at the TPR: Vrect

## 9.13.3.3 Differences from the default configuration

TPR PMPreference = NPM

## 9.13.3.4 Positioning

(0, 2)

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 9.13.4 Test procedure

1. Power on the PTxDUT  
2. Mate the PTxDUT and TPR.  
4. Let the TPR send SRQ/xceGain[GTARGET= 0.5, GSCALE=4]  
5. Let the TPR proceed to Power transfer phase.  
6. Set the TPR target load to the value in MODEXCAP[NPM Potential Load Power]  
7. Wait for the control to stabilise  
8. Set TPR to report $\mathrm { P \_ P R , e s t } = \mathrm { P \_ P R } + 6 6 9 \mathrm { \ m W }$  
9. Collect initial values $G _ { 1 }$ and $P _ { \mathrm { r e c t } _ { - 1 } }$ as follows:

3. Let the TPR send SRQ/xceMethod[Control Error Calculation Method=2] in the 360 kHz negotiation phase

a. Move outwards radially in a step size of 0.2 mm +/- 0.01 mm  
b. Wait for the control to stabilise for each step  
c. Return to step a until the PTx responds with:

i. NAK to XCE  
ii. RCS[Status = 1 (Reached maximum allocated power), OR 3 (Reached maximum supported voltage) ] to GET[Parameter = 5 (PTx Regulation Control Status)].

d. Record PLA\_2[PRECT] as $P _ { \mathrm { r e c t } _ { - 1 } }$

e. Send EPT/rst  
f. Send $\mathsf { M S R } [ \mathrm { A u x } = 1 ]$ after default gain measurement  
g. Set the TPR target load to 5 W. Set Vrect to Vrect\_target based on operating mode as described in table below.  
h. Wait for control to stabilise

i. Send the GET[INV] data packet. Record the PTxDUT response INV[Vinv] as INV1

j. Record Vrect as $V _ { \mathrm { r e c t 1 } }$

k. Calculate G \_ $\begin{array} { r } { G _ { 1 } = \frac { V _ { \mathrm { r e c t 1 } } } { \mathbf { I N V 1 } } } \end{array}$

l. Send MSR[Aux = 0]

10. Do not change the position of the PTxDUT and TPR.  
11. Set the TPR target load to Ptarget based on operating mode as described in table below.  
12. Collect initial values $G _ { 2 }$ and $P _ { \mathrm { r e c t } , 2 }$ as follows:

a. Move outwards radially from the final position used in step 9a. Use step size of 0.2 mm +/- 0.01 mm  
b. Wait for the control to stabilise for each step  
c. Return to step a until the PTx responds with:

i. NAK to XCE  
ii. RCS[Status = 1 (Reached maximum allocated power), OR 3 (Reached maximum supported voltage)] to GET[Parameter = 5 (PTx Regulation Control Status)].

d. Record PLA\_2[PRECT] as $P _ { \mathrm { r e c t _ { - } } }$ 2

e. Send EPT/rst  
f. Send MSR[Aux = 1] after default gain measurement  
g. Set the TPR target load to 5 W. Set Vrect to Vrect\_target based on operating mode as described in table below.  
h. Wait for control to stabilise

i. Send the GET[INV] data packet. Record the PTxDUT response INV[Vinv] as INV2

j. Record Vrect as $V _ { \mathrm { r e c t 2 } }$

k. Calculate

$$
G _ {2} = \frac {V _ {\mathrm{rect2}}}{\mathrm{INV2}}
$$

l. Send MSR[Aux = 0]

13. Calculate $G 4 _ { \mathrm { C } 0 }$ using the following formula:

$$
(P _ {\text { rect\_2 } + \text { ref2 }}) / \text { refl } / G _ {2}
$$

14. Calculate $P _ { \mathrm { r e c t 1 \_ c a l } }$ using the following formula:

$$
\min (A, \max (B, [ \operatorname{ref1} * G _ {1} * G 4 _ {\mathrm{C0}} - \operatorname{ref2} ]))
$$

15. Calculate the error percentage using the following formula:

$$
\text { Error } = | 1 0 0 * ((P _ {\text { rect1\_cal }} - P _ {\text { rect\_1 }}) / P _ {\text { rect\_1}}) |
$$

## 9.13.5 Test results

## 9.13.5.1 Pass

The test passes if and only if the following are met:

l Error <4%

9.13.6 Additional Tests

<table><tr><td>Test name</td><td>TPR PMPreference</td><td>G_C0 coefficients</td><td>TPR load power (step 6)</td><td>s_{Power-Mode}_ref1 (steps 13 &amp; 14)</td><td>s_{PowerMode}_ref2 (steps 13 &amp; 14)</td><td>A (step 14)</td><td>B (step 14)</td><td>Vrect_target (Steps 9g, 12g)</td><td>P target (step 11)</td></tr><tr><td>MPP.PTX.POW .G_C0.NPM</td><td>NPM</td><td>GMP[G_NPM_C0]</td><td>MODEXC-AP[NPM Potential Load Power]</td><td>166.67</td><td>148.33</td><td>20</td><td>5</td><td>12.5 V</td><td>15 W</td></tr><tr><td>MPP.PTX.POW .G_C0.HPM</td><td>HPM</td><td>GMP[G_HPM_C0]</td><td>MODEXC-AP[HPM Potential Load Power]</td><td>146.18</td><td>123.3</td><td>25</td><td>20</td><td>18 V</td><td>20 W</td></tr><tr><td>MPP.PTX.POW .G_C0.CPM</td><td>CPM</td><td>GMP[G_CPM_C0]</td><td>MODEXC-AP[CPM Potential Load Power]</td><td>146.18</td><td>148.33</td><td>25</td><td>5</td><td>12.5 V</td><td>15 W</td></tr></table>

## 9.14 MPP.PTX.POW.GAIN\_LINEARIZATION.TC1

## 9.14.1 Purpose

This test verifies PTx Gain Linearization Spec 1.

## 9.14.2 Applicability

l MPP15 PTx Products  
l MPP25 PTx Products

## 9.14.3 Setup

## 9.14.3.1 Test Tools

TPR#MPP4

## 9.14.3.2 Measurements

Vrect, Vrect\_target

## 9.14.3.3 Differences from the default configuration

l g\_target\_1 = 0.5  
l g\_target\_2 = 0.25

## 9.14.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 9.14.4 Test procedure

1. Mate the PTxDUT and the TPR.  
2. Let the PTxDUT initiate communications  
3. Let the TPR send SRQ/xceMethod[Control Error Calculation Method=2] in the 360 kHz negotiation phase  
4. Let the TPR send SRQ/xceGain[GTARGET=g\_target\_1, GSCALE=4]  
5. Let the TPR ramp to 100% of PTxDUT ECAP[potential load power].  
6. Wait until control stabilises.  
7. Let the TPR ramp its load power within a 50 microsecond period down to ECAP[Potential Load Power]/2  
8. TPR records Vrect value Vrect\_1 and target value Vrect\_target\_1 associated with the target power level of step 7.  
9. After sending the 1st XCE data packet after the load change in step 7, measure Vrect after the end of t\_active and before the start of the next data packet, record as Vrect\_after1.  
10. Calculate ∆Vrect\_1 = Vrect\_after1 - Vrect\_1  
11. Repeat step 3-10 with g\_target\_2.

## 9.14.5 Test results

## 9.14.5.1 Pass

The test passes if and only if the following are met:

l The following equations remain true:

l |∆Vrect\_1 / (Vrect\_target\_1 - Vrect\_1) - g\_target\_1| ≤ 0.4  
l |∆Vrect\_2 / (Vrect\_target\_2 - Vrect\_2) - g\_target\_2| ≤ 0.4

9.14.6 Additional Tests

<table><tr><td>Test Name</td><td>PTxDUT Positioning</td></tr><tr><td>MPP.PTX.POW.GAIN_LINEARIZATION.TC1</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.POW.GAIN_LINEARIZATION.TC2</td><td>(0, 2)</td></tr></table>

## 9.15 MPP.PTX.POW.POWER\_MODE\_TIMING\_LPM

## 9.15.1 Purpose

This test verifies the PTxDUT meets the requirements for the maximum t\_modecomplete and t\_ept\_modechange values stated in the MPP Communications Protocol book.

The test checks after starting up at 15 W, reducing to 3.75 W and switching to LPM, that the PTxDUT complies with:

l t\_modecomplete  
l t\_ept\_modechange

## 9.15.2 Applicability

l MPP15 Power Transmitter Products supporting NPM  
l MPP25 Power Transmitter Products supporting NPM

## 9.15.3 Setup

## 9.15.3.1 Test Tools

TPR#MPP4

## 9.15.3.2 Measurements

Output of the FSK Demodulator (TPR)

## 9.15.3.3 Differences from the default configuration

PM Preference = NPM

## 9.15.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 9.15.4 Test procedure

1. Power on the PTxDUT unmated  
2. Mate the PTxDUT with the TPR  
3. Proceed to 360 kHz Negotiation Phase  
4. Record MODECAP[Active Main Mode] as PowerMode\_0  
5. Set the TPR target load power = 15 W  
6. Proceed to Power Transfer phase  
7. Wait until Prect is greater than 11 W  
8. Set the TPR target load power = 3.25 W  
9. Wait for control to stabilize

10. Let the TPR request a mode change to LPM by sending MSR[Main Mode = LPM, Aux=0, Preference = 2]

11. If the PTxDUT sends MSS[SUCCESS, BUSY or FAIL], the test ends here

12. If the PTxDUT sends MSS[PENDING] then record t\_modecomplete

NOTE: Measure t\_modecomplete per the figure "Power Mode Select Request In Progress" in the MPP Communications Protocol book. This is the elapsed time from the end (stop bit) of the first MSS[PENDING] message, up until the beginning (start bit) of MSS or EPTR.

13. Let TPR respond with EPT/pmc when the PTxDUT sends EPTR and record t\_ept\_modechange

NOTE: Measure t\_ept\_modechange per the figure "Power Interruption using EPTR" in the MPP Communications Protocol book. This is the elapsed time from the end (stop bit) of the EPT/pmc message sent by the TPR, up until the beginning of digital ping (V\_rect > 200 mV) from the PTxDUT.

14. Wait until re-ping from PTxDUT

15. Let the TPR request MODECAP

16. Record the MODECAP[Active Main Mode] data packet in the 360 kHz negotiation phase as PowerMode\_1

## 9.15.5 Test results

## 9.15.5.1 Pass

The test passes if and only if the following are met:

l PowerMode\_0 ≠ LPM  
l PowerMode\_1 = Requested Mode in step 11  
l t\_modecomplete ≤ 7000 ms  
l t\_ept\_modechange ≤ 1200 ms

## 9.15.5.2 Inconclusive

In step 12 PTxDUT sends MSS[SUCCESS, BUSY, FAIL]

9.15.6 Additional Tests

<table><tr><td>Test Name</td><td>Applicability</td><td>PM Preference</td><td>Step 5 Target Power</td><td>Step 9 Target Power</td><td>Step 11 MSR [Main Mode] request</td></tr><tr><td>MPP.PTX.POW.POWER_MODE_TIMING_LPM</td><td>MPP15 and MPP25 PTx supporting NPM</td><td>NPM</td><td>15 W</td><td>3.25 W</td><td>LPM</td></tr><tr><td>MPP.PTX.POW.POWER_MODE_TIMING_HPM</td><td>MPP15 and MPP25 PTx supporting HPM</td><td>NPM</td><td>15 W</td><td>15 W</td><td>HPM</td></tr><tr><td>MPP.PTX.POW.POWER_MODE_TIMING_NPM</td><td>MPP15 and MPP25 PTx supporting HPM</td><td>HPM</td><td>15 W</td><td>3.25 W</td><td>NPM</td></tr></table>

## 9.15.7 MPP.PTX.POW.OVP\_FAST\_RECOVERY.TC1

## 9.15.7.1 Purpose

This test verifies PTx Fast Recovery Spec 1.

This test checks that during a load dump event, the PTx shall drive XCE convergence within the following constraints:

l With gain linearization enabled, the XCE convergence count shall be ≤ 15 data packets.  
l Without gain linearization, the XCE convergence count shall be ≤ 45 data packets.

## 9.15.7.2 Applicability

l MPP15 PTx Products  
l MPP25 PTx Products

## 9.15.7.3 Setup

## 9.15.7.3.1 Test Tools

TPR#MPP4

## 9.15.7.3.2 Measurements

l Output of the FSK Demodulator (TPR)  
l Rectified voltage, V\_rect

## 9.15.7.3.3 Differences from the default configuration

Vrect target set to 19 V.

## 9.15.7.3.4 Positioning

(0, 0) for the PTx DUT

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 9.15.7.4 Test procedure

1. Mate the PTxDUT and the TPR at position r=0 mm, z=0 mm.  
2. Let the TPR disable communications.  
3. Take Vrect measurements 10 ms ±1 ms before the TPR sends the SIG data packet during Digital\_Ping\_128kHz. Repeat for 5 pings.  
4. Record the Maximum rectified voltage as $\mathrm { V _ { r e c t \_ r e f _ { - } 0 } }$ .  
5. Increase z by 1 mm, repeat step 3 and 4, record the rectified voltage as $\mathrm { V _ { r e c t \_ r e f _ { - } 1 } }$  
6. Increase z by 1 mm, (z=2 mm now) repeat step 3 and 4, record the rectified voltage as $\mathrm { V } _ { \mathrm { r e c t \_ r e f } _ { - } 2 }$  
7. Determine $\mathtt { Z } _ { \mathrm { m a x \_ g a i n } }$ by finding the maximum between $\mathrm { \Delta V _ { r e c t . } }$ \_ref\_0, $\mathsf { V } _ { \mathrm { r e c t \_ r e f } _ { - } 1 }$ and $\mathrm { \Delta V _ { r e c t } }$ \_ref\_2.

l $\mathrm { i f } \ \mathrm { V } _ { \mathrm { r e c t \_ r e f \_ } 0 \ \mathrm { i } } s$ maximum, then $\mathbf { z } _ { \mathrm { m a x } \_ \mathrm { g a i n } } = 0$ mm.  
l else if $\mathsf { V } _ { \mathrm { r e c t \_ r e f } _ { - } 1 }$ is maximum, then $\mathrm { z _ { m a x \_ g a i n } = 1 \ m m }$ .  
l else if $\mathrm { V } _ { \mathrm { r e c t \_ r e f } 2 }$ is maximum, then $\mathrm { z _ { m a x \_ g a i n } } = 2 \ \mathrm { m n }$ .

8. Unmate the PTxDUT from the TPR.

9. Let the TPR enable communications.

10. Proceed to place the PTxDUT at the $\mathtt { z } _ { \mathrm { m a x } \_ { \mathrm { g a i n } } }$ position derived in step 7.

11. Let the PTxDUT initiate communications and proceed to the power transfer phase.

12. Set the TPR to ramp the load up to the potential load power advertised by the PTxDUT.

13. Wait until control stabilises.

14. Set the TPR load current to 400 mA within 50 us of the last XCE data packet.

15. Set $\mathrm { t _ { x c e \_ i n t e r v a l } } { = 8 0 }$ ms ±10 ms between consecutive XCE data packets.

16. Initiate count of XCE data packets.

17. Wait until control stabilises.

18. Stop the count of XCE data packets.

NOTE: The count includes the XCE data packets used to determine that power control has stabilised.

## 9.15.7.5 Test results

## 9.15.7.5.1 Pass

The test passes if and only if the following are met:

l During a load dump event, without gain linearization the XCE data packet count is $\le 4 5$

## 9.15.7.6 Additional tests

<table><tr><td>Test Name</td><td>Differences from default configuration</td><td>Pass Criteria</td></tr><tr><td>MPP.PTX.POW.OVP_FAST_RECOVERY.TC2</td><td>Gain linearization is enabled</td><td>During OVP recovery, with gain linearization the XCE data packet count is ≤ 15.</td></tr></table>

## 10. Compliance with MPP-Legacy receivers

## 10.1 MPP.PTX.POW.LEGACY\_PRX

## 10.1.1 Purpose

The purpose of this test is to guarantee that the PTxDUT is able to support charging for MPP-legacy PRx products.

## 10.1.2 Applicability

All MPP Power Transmitter Products

## 10.1.3 Setup

Test Tools:

TPR#MPP1

## Measurements:

l Receiver (TPR) rectifier voltage $\mathtt { V } _ { \mathrm { r e c t } }$  
l Rectifier current, I $\mathrm { I } _ { \mathrm { r e c t . } }$  
l TPR power from RP8 packet.

Differences from the default configuration for both 128 kHz and 360 kHz:

l ID packet (0x71) contains:

l "Manufacturer Code" set to 0x005A  
l "Major version" set to 0x1  
l "Minor version" set to 0x2

l XID packet (0x81) contains:

l "XID Selector" (byte B0) set to 0xFE,  
l "Restricted" (byte B1, bit 7) set to ONE  
l "Mfg Rsvd" (byte B2, bits 6-7) set bit 7 to ZERO, set bit 6 to ONE  
l Mfg Rsvd" (byte B7) set to 0x10

## Positioning:

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr></table>

## 10.1.4 Test Procedure

1. Mate the PTxDUT and TPR at Position#1.  
2. Set TPR initial target Vrect=15 V, Load current=50 mA.  
3. Let the PTxDUT initiate communications and proceed to power transfer.  
4. Wait up to maximum of 30 seconds or until control stabilises.  
5. Set TPR to start sending CEV=0 for each control error packet.  
6. Set TPR Load current = 440 mA.  
7. Use CE packets to reach Vrect target = 11.363 V. (5 W/0.44 A = 11.363 V, 5 W is target power)  
8. Wait up to maximum of 30 seconds or until control stabilises.  
9. Record RP8 packets for 2 seconds.  
10. Record the power signal frequency $\mathbf { f } _ { \mathrm { o p } }$  
11. Get the average power from step 9, record as $\mathrm { R P 8 }$ average

## 10.1.5 Test Result

## Pass

The test passes if all conditions below are met.

l 359.46 kHz < fop <360.54 kHz  
l $\mathrm { R P 8 } _ { \mathrm { a v e r a g e } } > 4 . 5 \mathrm { ~ W }$

## Fail

Any of the above parameters outside pass range.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 10.1.6 Additional Test

Repeat the test with different position.

<table><tr><td>Test</td><td>Position #</td><td>Note</td></tr><tr><td>P2</td><td>2</td><td></td></tr></table>

# 11. Compliance with communications physical layer requirements

## 11.1 MPP.PTX.PHY.ASK\_DEMOD.ILOAD\_P1

## 11.1.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product can receive ASK messages with low modulation.

This test is to verify the requirements in MPP System Specification, PTx ASK Spec 1.

## 11.1.2 Applicability

All MPP Power Transmitter products

## 11.1.3 Setup

Test Tools

TPR#MPP1

Differences from the default configuration

None

Position (state spacing) Requirement

There are 4 positions required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr><tr><td>3</td><td>3</td><td>3</td></tr><tr><td>4</td><td>4</td><td>3</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## Measurements

l None

## 11.1.4 Test Procedure

1. Mate the PTxDUT and TPR at Position 1  
2. Configure the TPR to use a DC Load of 3.75 W $( \mathsf { V } _ { \mathrm { R E C T \_ T A R G E T } } = 1 2 \mathrm { \nabla } \mathrm { V } , \mathrm { I } _ { \mathrm { L O A D } } = 3 1 2 . 5 \mathrm { \ m A } )$  
3. Configure the TPR to use ASK Modulation as follows:

l when operating at 128 kHz: by DC load current with step size of MPP\_TPR\_ASK\_ILOAD\_LOW\_128kHz mA

l when operating at 360 kHz: by DC load current with step size of MPP\_TPR\_ASK\_ILOAD\_LOW\_360kHz mA (refer to MPP Power Transmitter Test Tools book for values)

4. Allow the PTxDUT to begin power transfer  
5. Wait until control stabilises  
6. Monitor for 5 seconds  
7. Configure the TPR to use a DC Load of 7.5 W $( \mathsf { V } _ { \mathrm { R E C T \_ T A R G E T } } = 1 2 \mathrm { \ V } , \mathrm { I } _ { \mathrm { L O A D } } = 6 2 5 \mathrm { \ m A } )$  
8. Wait until control stabilises  
9. Monitor for 5 seconds  
10. Configure the TPR to use a DC Load of 7.5 W $( \mathsf { V } _ { \mathrm { R E C T \_ T A R G E T } } = 1 4 \mathrm { V } , \mathrm { I } _ { \mathrm { L O A D } } = 5 3 6 \mathrm { m A } )$  
11. Wait until control stabilises  
12. Monitor for 5 seconds  
13. Configure the TPR to use a DC Load of 15 W $( \mathsf { V } _ { \mathrm { R E C T \_ T A R G E T } } = 1 4 \mathrm { V } , \mathrm { I } _ { \mathrm { L O A D } } = 1 0 7 1 \mathrm { \ m A } )$  
14. Wait until control stabilises  
15. End power transfer

## NOTE:

l For positions 3 and 4, a reduced DC load is used

## 11.1.5 Test Result

## Pass

The test passes if all of the following conditions are met:

l The PTxDUT reaches a stable operating point  
l Final $\mathrm { V } _ { \mathrm { R E C T } } \geq 0 . 9 7 2 ^ { \ast } \mathrm { V }$ RECT\_TARGET  
l Final $\mathrm { P _ { R E C T } } \geq 0 . 9 6 3 \ ^ { * } \mathrm { V _ { R E C T \_ T A R G E T } } \ ^ { * } \mathrm { I _ { L o a d } }$

## Fail

The test fails if any of the following occurs:

l The PTxDUT does not reach a stable operating point  
l Final $\mathrm { V } _ { \mathrm { R E C T } } < 0 . 9 7 2 ^ { \ast } \mathrm { V }$ RECT\_TARGET  
l Final $\mathrm { P _ { R E C T } } < 0 . 9 6 3 \ ^ { * } \mathrm { V _ { R E C T \_ T A R G E T } } \ ^ { * } \mathrm { I _ { L o a d } }$

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 11.1.6 Additional Tests

Apart from differences in the Position, DC Load Power and ASK modulation type, the tests listed in the table below are identical to test MPP.PTX.PHY.ASK\_DEMOD.ILOAD\_P1 .

<table><tr><td>Test</td><td>Position</td><td>ASK Modulation at 128 kHz</td><td>ASK Modulation at 360 kHz</td><td>DC Load Power</td></tr><tr><td>ILOAD_P2</td><td>2</td><td rowspan="3">DC load, step size MPP_TPR_ASK_ILOAD_LOW_128kHz mA</td><td rowspan="3">DC load, step size MPP_TPR_ASK_ILOAD_LOW_360kHz mA</td><td>4 values, same as ILOAD_P1</td></tr><tr><td>ILOAD_P3</td><td>3</td><td rowspan="2">Single value only; VRECT_TARGET = 12 V, ILOAD = 208 mA</td></tr><tr><td>ILOAD_P4</td><td>4</td></tr><tr><td>RAC_P1</td><td>1</td><td rowspan="4">Switched resistor on AC side of TPR rectifier, value MPP_TPR_ASK_RAC_LOW_128kHz Ω</td><td rowspan="4">Switched resistor on AC side of TPR rectifier, value MPP_TPR_ASK_RAC_LOW_360kHz Ω</td><td rowspan="2">4 values, same as ILOAD_P1</td></tr><tr><td>RAC_P2</td><td>2</td></tr><tr><td>RAC_P3</td><td>3</td><td rowspan="2">Single value only;  $V_{\text{RECT\_TARGET}} = 12 \text{ V}, I_{\text{LOAD}} = 208 \text{ mA}$ </td></tr><tr><td>RAC_P4</td><td>4</td></tr><tr><td>CAP_P1</td><td>1</td><td rowspan="4">Switched capacitor from AC1 to ground and AC2 to ground, value MPP_TPR_ASK_CAP_LOW_128kHz nF</td><td rowspan="4">DC load, step size 50 ±0.6% of setting ±1 mA</td><td rowspan="2">4 values, same as ILOAD_P1</td></tr><tr><td>CAP_P2</td><td>2</td></tr><tr><td>CAP_P3</td><td>3</td><td rowspan="2">Single value only;  $V_{\text{RECT\_TARGET}} = 12 \text{ V}, I_{\text{LOAD}} = 208 \text{ mA}$ </td></tr><tr><td>CAP_P4</td><td>4</td></tr></table>

NOTE: Refer to MPP Power Transmitter Test Tools book for TPR modulator specifications.

## 11.2 MPP.PTX.PHY.ASK\_FCLK.LOW

## 11.2.1 Purpose

The purpose of this test is to verify that the Power Transmitter product's ASK reception and demodulation method operates with ASK modulation clock rates $\operatorname { \rho } ( \operatorname { f } _ { \mathrm { C L K } } )$ of 2 kHz ±4%.

This test is to verify the requirements in MPP System Specification, PTx ASK Spec 1.

## 11.2.2 Applicability

All MPP Power Transmitter products

## 11.2.3 Setup

Test Tools

TPR#MPP1

## Differences from the default configuration

None

## Positioning

One position is required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## Measurements

l None

## 11.2.4 Test Procedure

1. Configure the TPR to use a DC Load of 15 $ { N } \left(  { \mathrm { V } _ { \mathrm { R E C T } , \mathrm { T A R G E T } } } = 1 4  { \mathrm { V } } ,  { \mathrm { I } _ { \mathrm { L O A D } } } = 1 0 7 1  { \mathrm { m A } } \right)$  
2. Configure the TPR to use the ASK modulation clock rate $\mathsf { f } _ { \mathrm { C L K } }$ of 1.92 kHz  
3. Allow the PTxDUT to begin power transfer  
4. Wait until negotiation finishes and control stabilises  
5. End power transfer

## 11.2.5 Test Result

## Pass

The test passes if all of the following conditions are met:

l The PTxDUT reaches a stable operating point.  
l Final $\mathsf { V } _ { \mathrm { R E C T } } \geq 1 3 . 7 \mathrm { ~ V ~ }$  
l Final $\mathrm { P _ { R E C T } } \geq 1 4 . 6 \ \mathrm { W }$

## Fail

The test fails if any of the following occurs:

l The PTxDUT does not reach a stable operating point.  
l Final $\mathrm { V } _ { \mathrm { R E C T } } < 1 3 . 7 \ : \mathrm { V }$  
l Final $\mathrm { P _ { R E C T } } < 1 4 . 6 \ \mathrm { W }$

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 11.2.6 Additional Tests

Apart from differences in the ASK modulation clock rate $\mathrm { f } _ { \mathrm { C L K } } ,$ the tests listed in the table below are identical to test MPP.PTX.PHY.ASK\_FCLK.LOW.

<table><tr><td>Test</td><td>ASK Modulation Clock fCLK</td></tr><tr><td>MPP.PTX.PHY.ASK_FCLK.HIGH</td><td>2.08 kHz</td></tr></table>

## 11.3 MPP.PTX.PHY.ASK\_PREAMBLE.SHORT

## 11.3.1 Purpose

The purpose of this test is to verify that the Power Transmitter product's ASK reception and demodulation method operates beyond the specified 11-25 bit long preambles sent by Power Receiver products.

This test is to verify the requirements in MPP System Specification, PTx ASK Spec 1.

## 11.3.2 Applicability

All MPP Power Transmitter products

## 11.3.3 Setup

Test Tools

TPR#MPP1

Differences from the default configuration

None

Positioning

One position is required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## Measurements

l None

## 11.3.4 Test Procedure

1. Configure TPR to use a DC Load of 15 W $( \mathsf { V } _ { \mathrm { R E C T \_ T A R G E T } } = 1 4 \mathrm { \ V } , \mathrm { I } _ { \mathrm { L O A D } } = 1 0 7 1 \mathrm { \ m A } )$  
2. Configure TPR to use the ASK packet preamble length of 10 bits  
3. Allow Power Transmitter Product to begin power transfer  
4. Wait until negotiation finishes and control stabilises  
5. End power transfer

## 11.3.5 Test Result

## Pass

The test passes if all of the following conditions are met:

l The PTxDUT reaches a stable operating point  
l Final $\mathrm { V } _ { \mathrm { R E C T } } \geq 1 3 . 7 \mathrm { V }$  
l Final $\mathrm { P _ { R E C T } } \geq 1 4 . 6 \ \mathrm { W }$

## Fail

The test fails if any of the following occurs:

l The PTxDUT does not reach a stable operating point  
l Final $\mathrm { V } _ { \mathrm { R E C T } } < 1 3 . 7 \ : \mathrm { V }$  
l Final $\mathrm { P _ { R E C T } } < 1 4 . 6 \ \mathrm { W }$

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 11.3.6 Additional Tests

Apart from differences in the ASK packet preamble length, the tests listed in the table below are identical to test MPP.PTX.PHY.ASK\_PREAMBLE.SHORT .

<table><tr><td>Test</td><td>ASK packet preamble length</td></tr><tr><td>MPP.PTX.PHY.ASK_PREAMBLE.LONG</td><td>26</td></tr></table>

## 11.4 MPP.PTX.PHY.ASK\_ENCODING.PARITYBITS

## 11.4.1 Purpose

The purpose of this test is to verify that the Power Transmitter product's ASK demodulation method discards packets with incorrect parity bit values.

This test is to verify the requirements in MPP System Specification, PTx ASK Spec 1.

## 11.4.2 Applicability

All MPP Power Transmitter products

## 11.4.3 Setup

Test Tools

TPR#MPP1

Differences from the default configuration

None

Positioning

One position is required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## Measurements

l None

## 11.4.4 Test Procedure

1. Configure the TPR to use a DC Load of 15 W (VRECT\_TARGET = 14 V, ILOAD = 1071 mA).  
2. Allow the PTxDUT to begin power transfer.  
3. Wait until control stabilises.  
4. Configure the TPR to not send SIG packets so that, in the event that the PTx attempts to restart the power transfer, the system will not proceed past the Digital\_Ping\_128kHz stage.  
6. Monitor for 5 seconds.  
7. End power transfer (if PTxDUT has not already done so).

5. Configure the TPR to impair XCE packets by inverting the parity bit of their Message bytes (but not the Header or Checksum bytes) for the following period of 5 seconds.

## 11.4.5 Test Result

## Pass

The test passes if the PTxDUT:

l Achieves stable power delivery at step 4 of the test procedure, and  
l Ends power transfer within $\mathrm { t _ { x c e \_ t i m e o u t } + t _ { t e r m i n a t e } }$ from the end of the last non-impaired XCE data packet.

## Fail

Any of the above parameters are outside the pass range.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 11.4.6 Additional Tests

Apart from differences in the XCE packet impairment, the tests listed in the table below are identical to test MPP.PTX.PHY.ASK\_ENCODING.PARITYBITS .

<table><tr><td>Test</td><td>Packet Impairment</td></tr><tr><td>MPP.PTX.PHY.ASK_ENCODING.CHECKSUM</td><td>inverting the checksum byte (and leaving all parity bits as normal)</td></tr></table>

## 11.5 MPP.PTX.PHY.FSK\_MOD.TC1

## 11.5.1 Purpose

The purpose of this test is to verify that the Power Transmitter product's FSK modulation method: produces an appropriate frequency change between operating and modulating frequencies; transmits data at appropriate bit rates; transmits MPP ACK Response patterns; and, if applicable, applies frequency dithering with an appropriate dither pattern length.

This test is to verify the requirements in MPP System Specification, PTx FSK Spec 1, PTx FSK Spec 2, PTx FSK Spec 3, PTx FSK Spec 6 and PTx FSK Spec 14.

## 11.5.2 Applicability

All MPP Power Transmitter products

## 11.5.3 Setup

Test Tools

TPR#MPP1

## Differences from the default configuration

The Pol and Depth fields of the TPR configuration (CFG) packet shall be set to Negative and 2, respectively.

## Positioning

One position is required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## Measurements

l The cycle length of the Power Signal

## 11.5.4 Test Procedure

1. Wait until the PTxDUT begins a Digital Ping at 360 kHz  
2. Beginning 1.75 ms after the end of the CFG data packet, where the reference time for the end of the CFG packet is defined as the edge at the centre of the final STOP bit, measure the frequency $\mathrm { f _ { o p } }$ of the Power Signal averaged over 128 cycles of the Power Signal  
3. Capture the MPP Response Pattern:

a. For a period of 25 ms, measure the cycle length (i.e. period) of the Power Signal $\mathrm { T } _ { \mathrm { C \_ r a w } }$ with a resolution of 2 ns or better  
b. Apply a 16-sample Moving Average filter to $\mathrm { T _ { C \_ r a w } }$ to yield a filtered signal $\mathrm { T } _ { \mathrm { C } , \mathrm { f i l } 1 }$  
c. Prepare an eye diagram using $\mathrm { U I } = 2 5 6$ cycles and other settings per Eye Diagram Measurement Defaults

4. Capture other FSK packets and Response Patterns during the Negotiation phase:

a. Measure the cycle length (i.e. period) of the Power Signal $\mathrm { T } _ { \mathrm { C \_ r a w } }$ with a resolution of 2 ns or better until the TPR finishes receiving any FSK transmission sent in response to the ${ \mathrm { S R Q } } / { \mathrm { e n } }$ packet  
b. Apply a 16-sample Moving Average filter to $\mathrm { T _ { C \_ r a w } }$ to yield a filtered signal $\mathrm { T _ { C , f i l t } }$  
c. For each individual FSK packet or Response Pattern, prepare an eye diagram using settings per Eye Diagram Measurement Defaults​

5. End power transfer.  
6. Evaluate the Eye Diagram Measurements of the MPP Response Pattern against the below thresholds. If all thresholds are satisfied, set $\mathtt { M P P r e s p o n s e } _ { \mathtt { p a s s } } = \mathtt { t r u e } ;$ otherwise set MPPresponse $_ { \mathrm { p a s s } } = \mathrm { f a l s e }$  
7. Evaluate the Eye Diagram Measurements all other FSK packets or Response Patterns individually against the below thresholds. Count the number of individual FSK packets and/or Response Patterns which satisfy all thresholds and the total number of individual FSK packets and/or Response Patterns as $\Nu _ { \mathrm { p a s s } }$ and $\mathrm { \Delta N _ { t o t a l } , }$ respectively.

<table><tr><td colspan="4">MPP.PTX.PHY.FSK_MOD.TC1 Test Limits</td></tr><tr><td>Measured Quantity</td><td>Limits for MPP Response</td><td>Limits for XID, ECAP, PLAP</td><td>Unit</td></tr><tr><td>fop</td><td colspan="2">359.46 ≤ fop≤ 360.54</td><td>kHz</td></tr><tr><td>μLO-μHI</td><td colspan="2">-56.8 ≤ (μLO-μHI) ≤ -46.2</td><td>ns</td></tr><tr><td>SNR</td><td colspan="2">≥ 15</td><td>dB</td></tr><tr><td>μt2 - μt1</td><td>Not evaluated</td><td>63 ≤ (μt2 - μt1) ≤ 65</td><td>cycles</td></tr><tr><td>σt1</td><td rowspan="2">Not evaluated</td><td rowspan="2">≤ 2</td><td rowspan="2">cycles</td></tr><tr><td>σt2</td></tr></table>

## NOTES:

l Frequency dithering of the Power Signal is removed by the moving average filter  
l This test procedure does not change depending on whether or not the Power Transmitter Product employs frequency dithering

## 11.5.5 Test Result

## Pass

The test passes if all of the following conditions are met:

l MPPresponsepass = true  
l $\mathrm { N } _ { \mathrm { t o t a l } } \geq 2$  
l Npass ≥ max( floor(Ntotal \* 95%), 1 )

## Fail

The test passes if any of the following conditions are met:

l No MPP Response Pattern found  
l MPPresponsepass = false  
l $\mathrm { N _ { t o t a l } } < 2$  
l Npass < max( floor(Ntotal \* 95%), 1 )

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 11.6 MPP.PTX.PHY.FSK\_MOD.TC3

NOTE: to avoid confusion with Qi v1.3 ptx-compliance test MP.TX.COM.MOD.TC2 there is currently no MPP.PTX.PHY.FSK\_MOD.TC2 test.

## 11.6.1 Purpose

The purpose of this test is to verify that the Power Transmitter product's FSK modulation method: produces an appropriate frequency change between operating and modulating frequencies; transmits data at appropriate bit rates; transmits MPP ACK Response patterns; and, if applicable, applies frequency dithering with an appropriate dither pattern length.

This test is to verify the requirements in MPP System Specification, PTx FSK Spec 1, PTx FSK Spec 2, PTx FSK Spec 3, PTx FSK Spec 6 and PTx FSK Spec 13.

## 11.6.2 Applicability

All MPP Power Transmitter products

## 11.6.3 Setup

Test Tools

TPR#MPP1

Differences from the default configuration

None

Positioning

One position is required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## Measurements

l The cycle length of the Power Signal

## 11.6.4 Test Procedure

1. Wait until the PTxDUT begins a Digital Ping at 128 kHz  
2. Beginning 1.75 ms after the end of the CFG data packet, where the reference time for the end of the CFG packet is defined as the edge at the centre of the final STOP bit, measure the frequency $\mathrm { f _ { o p } }$ of the Power Signal averaged over 128 cycles of the Power Signal  
3. Capture the MPP Response Pattern:

a. For a period of 40 ms, measure the cycle length (i.e. period) of the Power Signal $\mathrm { T } _ { \mathrm { C \_ r a w } }$ with a resolution of 2 ns or better  
b. Apply a 16-sample Moving Average filter to $\mathrm { T _ { C \_ r a w } }$ to yield a filtered signal $\mathrm { T _ { C , f i l t } }$  
c. Prepare an eye diagram per Eye Diagram Measurement Defaults, with UI = 256 cycles and other settings per default.

4. Capture other FSK packets and Response Patterns during the Negotiation phase:

a. Measure the cycle length (i.e. period) of the Power Signal $\mathrm { T } _ { \mathrm { C \_ r a w } }$ with a resolution of 2 ns or better until the TPR finishes receiving any FSK transmission sent in response to the SRQ/en packet  
b. Apply a 16-sample Moving Average filter to $\mathrm { T } _ { \mathrm { C \_ r a w } }$ to yield a filtered signal $\mathrm { T _ { C , f i l t } }$  
c. Prepare an eye diagram per Eye Diagram Measurement Defaults​

5. End power transfer  
6. Evaluate the Eye Diagram Measurements of the MPP Response Pattern against the below thresholds. If all thresholds are satisfied, set $\mathtt { M P P r e s p o n s e } _ { \mathtt { p a s s } } = \mathtt { t r u e } ;$ otherwise set MPPresponse $_ { \mathrm { p a s s } } = \mathrm { f a l s e }$  
7. Evaluate the Eye Diagram Measurements of all other FSK packets or Response Patterns individually against the below thresholds. Count the number of individual FSK packets and/or Response Patterns which satisfy all thresholds and the total number of individual FSK packets and/or Response Patterns as $\Nu _ { \mathrm { p a s s } }$ and $\mathrm { \Delta N _ { t o t a l } , }$ respectively.

<table><tr><td colspan="4">MPP.PTX.PHY.FSK_MOD.TC3 Test Limits</td></tr><tr><td>Measured Quantity</td><td>Limits for MPP Response</td><td>Limits for XID packet</td><td>Unit</td></tr><tr><td> $f_{op}$ </td><td colspan="2">127.5 ≤  $f_{op}$ ≤ 128.5</td><td>kHz</td></tr><tr><td> $\mu_{HI}-\mu_{LO}$ </td><td colspan="2">139 ns ≤ ( $\mu_{HI}-\mu_{LO}$ )≤ 153 ns</td><td>ns</td></tr><tr><td>SNR</td><td colspan="2">≥ 20</td><td>dB</td></tr><tr><td> $\mu_{t2} - \mu_1$ </td><td>Not evaluated</td><td>63 ≤ ( $\mu_{t2} - \mu_1$ ) ≤ 65</td><td>cycles</td></tr><tr><td> $\sigma_{t1}$ </td><td rowspan="2">Not evaluated</td><td rowspan="2">≤ 2</td><td rowspan="2">cycles</td></tr><tr><td> $\sigma_{t2}$ </td></tr></table>

## NOTES:

l Frequency dithering of the Power Signal is removed by the moving average filter  
l This test procedure does not change depending on whether or not the Power Transmitter Product employs frequency dithering.

## 11.6.5 Test Result

## Pass

The test passes if all of the following conditions are met:

l MPPresponsepass = true  
l $\mathrm { N _ { t o t a l } } = 1$  
l $\mathrm { N _ { p a s s } } { = 1 }$

## Fail

The test fails if any of the following conditions are met:

l $\mathtt { M P P r e s p o n s e } _ { \mathtt { p a s s } } = \mathtt { f a l s e }$  
l $\mathrm { N } _ { \mathrm { t o t a l } } = 0$  
l $\Nu _ { \mathrm { p a s s } } = 0$

l No MPP Response Pattern found

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 11.7 MPP.PTX.PHY.FSK\_PATTERN\_NOPREAMBLE

## 11.7.1 Purpose

The purpose of this test is to verify that the Power Transmitter product sends FSK Response Patterns without preamble.

This test is to verify the requirements in MPP System Specification, PTx FSK Spec 7.

## 11.7.2 Applicability

All MPP Power Transmitter products

## 11.7.3 Setup

Test Tools

TPR#MPP1

Differences from the default configuration

None

Positioning

One position is required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## Measurements

l None

## 11.7.4 Test Procedure

1. Wait until the PTxDUT begins a Digital Ping at 360 kHz  
2. Capture FSK Response Patterns for duration of the Configuration phase  
3. Wait until negotiation finishes and control stabilises  
4. Capture FSK Response Patterns for a period of 15 seconds  
5. End power transfer  
6. For each captured FSK Response Pattern, calculate the number of preamble bits $\mathrm { N _ { P } } .$  
7. If an MPP Response Pattern is detected with $\mathrm { N } _ { \mathrm { P } } = 0 .$ , set $\mathtt { M P P r e s p o n s e } _ { \mathtt { p a s s } } = \mathtt { t r u e } ;$ otherwise set MPPresponsepass = false.  
8. For all other Response Patterns, count the number of Response Patterns where $\mathrm { N } _ { \mathrm { P } } = 0$ and the total number of Response Patterns to find $\Nu _ { \mathrm { p a s s } }$ and $\mathrm { \Delta N _ { t o t a l } , }$ , respectively.

## NOTE:

l different FSK data rates are used in the Configuration phase and all other phases; refer to the MPP System Specification for further information  
l the FSK preamble for MPP is '1111', which exactly matches the start of the ACK Response Pattern '1111 1111.' Therefore, as a practical matter, it may be preferable to test that the ACK pattern does not have extraneous trailing bits  
l all individual Response Patterns should be counted. For example, if 'ACK', 'ACK', 'ACK', 'NAK' are detected, this counts as 4.

## 11.7.5 Test Result

## Pass

The test passes if all of the following conditions are met:

l MPPresponsepass = true  
l $\mathrm { N } _ { \mathrm { t o t a l } } \geq 2$  
l Npass ≥ max( floor(Ntotal \* 95%), 1 )

## Fail

The test fails if any of the following conditions are met:

l No MPP Response Pattern found  
l MPPresponsepass = false  
l $\mathrm { N _ { t o t a l } } < 2$  
l Npass < max( floor(Ntotal \* 95%), 1 )

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 11.8 MPP.PTX.PHY.ASK\_DEMOD\_360.LPM.P1

## 11.8.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product can receive ASK messages in LPMs. This test is to verify PTx ASK Spec 1 requirement in the MPP System book.,

## 11.8.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 11.8.3 Setup

## 11.8.3.1 Test Tools

TPR#MPP4

## 11.8.3.2 Measurements

l Prect on the TPR  
l Vrect on the TPR

## 11.8.3.3 Differences from the default configuration

TPR PMpreference = LPM

## 11.8.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 11.8.4 Test procedure

1. Mate PTxDUT to the TPR and proceed to power transfer phase.  
2. Let the TPR ramp load power to Prect\_ target1={MODEXCAP[LPM Potential Load Power]} and Vrect\_ target1= {MODEXCAP[LPM Ref1]}  
3. Wait until control stabilises  
4. For 1 minute record the Prect and Vrect values from the transmitted PLA\_2 data packets and record their average values as Prect1 and Vrect1 respectively.  
5. Let TPR ramp down to Prect\_target2=1W and Vrect\_target2 = Default TPR Vrect\_target (see Load and Vrect settings section of the MPP Power Transmitter Test Tools book)  
6. Wait until control stabilises  
7. For 1 minute record the Prect and Vrect values from the transmitted PLA\_2 data packets and record their average values as Prect2 and Vrect2 respectively.

## 11.8.5 Test results

## 11.8.5.1 Pass

The test passes if all of the following conditions are met:

l Prect1 ≥ Prect\_target1 - 0.1 W  
l Vrect1 = Vrect\_target1 ± 0.25 V  
l Prect2 ≥ 0.9 W  
l Vrect2 = Vrect\_target2 ±0.25 V

## 11.8.6 Additional Tests

Modify the test settings and steps as per the table below for each additional test.

<table><tr><td>Test Name</td><td>Differences from the default configuration</td><td>Positioning (r, z)</td><td>Step 2Prect_target1 and Vrect_target1</td></tr><tr><td colspan="4">Load Modulation</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_LPM_P1</td><td>TPR PMpreference = LPM</td><td>(0, 0)</td><td>Prect_target1 = MODEXCAP LPM Potential Power, Vrect_target1 = MODEXCAP[LPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_NPM_P1</td><td>TPR PMpreference = NPM</td><td>(0, 0)</td><td>Prect_target1 = MODEXCAP NPM Potential Power, Vrect_target1 = MODEXCAP[NPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_HPM_P1</td><td>TPR PMpreference = HPM</td><td>(0, 0)</td><td>Prect_target1 = MODEXCAP HPM Potential Power, Vrect_target1 = MODEXCAP[HPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CPM_P1</td><td>TPR PMpreference = CPM</td><td>(0, 0)</td><td>Prect_target1 = MODEXCAP CPM Potential Power, Vrect_target1 = MODEXCAP[CPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_LPM_P2</td><td>TPR PMpreference = LPM</td><td>(0, 2)</td><td>Prect_target1 = MODEXCAP LPM Potential Power, Vrect_target1 = MODEXCAP[LPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_NPM_P2</td><td>TPR PMpreference = NPM</td><td>(0, 2)</td><td>Prect_target1 = MODEXCAP NPM Potential Power, Vrect_target1 = MODEXCAP[NPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_HPM_P2</td><td>TPR PMpreference = HPM</td><td>(0, 2)</td><td>Prect_target1 = MODEXCAP HPM Potential Power, Vrect_target1 = MODEXCAP[HPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CPM_P2</td><td>TPR PMpreference = CPM</td><td>(0, 2)</td><td>Prect_target1 = MODEXCAP CPM Potential Power, Vrect_target1 = MODEXCAP[CPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_LPM_P3</td><td>TPR PMpreference = LPM</td><td>(2, 2)</td><td>Prect_target1 = min(MODEXCAP LPM Potential Power, 15W), Vrect_target1 = MODEXCAP[LPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_NPM_P3</td><td>TPR PMpreference = NPM</td><td>(2, 2)</td><td>Prect_target1 = min(MODEXCAP NPM Potential Power, 15W), Vrect_target1 = MODEXCAP[NPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_HPM_P3</td><td>TPR PMpreference = HPM</td><td>(2, 2)</td><td>Prect_target1 = min(MODEXCAP HPM Potential Power, 15W), Vrect_target1 = MODEXCAP[HPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CPM_P3</td><td>TPR PMpreference = CPM</td><td>(2, 2)</td><td>Prect_target1 = min(MODEXCAP CPM Potential Power, 15W), Vrect_target1 = MODEXCAP[CPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_LPM_P4</td><td>TPR PMpreference = LPM<br>Do not perform Gain Measurement<br>Set MSR [AUX=0] in 128 kHz and 360 kHz negotiation phase</td><td>(3, 3)</td><td>Prect_target1 = min(MODEXCAP LPM Potential Power, 5W), Vrect_target1 = MODEXCAP[LPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_NPM_P4</td><td>TPR PMpreference = NPM<br>Do not perform Gain Measurement<br>Set MSR [AUX=0] in 128 kHz and 360 kHz negotiation phase</td><td>(3, 3)</td><td>Prect_target1 = min(MODEXCAP NPM Potential Power, 5W), Vrect_target1 = MODEXCAP[NPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_HPM_P4</td><td>TPR PMpreference = HPM<br>Do not perform Gain Measurement<br>Set MSR [AUX=0] in 128 kHz and 360 kHz negotiation phase</td><td>(3, 3)</td><td>Prect_target1 = min(MODEXCAP HPM Potential Power, 5W), Vrect_target1 = MODEXCAP[HPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CPM_P4</td><td>TPR PMpreference = CPM<br>Do not perform Gain Measurement<br>Set MSR [AUX=0] in 128 kHz and 360 kHz negotiation phase</td><td>(3, 3)</td><td>Prect_target1 = min(MODECAP Potential Power, 5W), Vrect_target1 = MODEXCAP[CPM Ref1]</td></tr><tr><td colspan="4">Capacitive Modulation</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_LPM_P1</td><td>TPR cap modulation, PMpreference = LPM</td><td>(0, 0)</td><td>Prect_target1 = MODEXCAP LPM Potential Power, Vrect_target1 = MODEXCAP[LPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_NPM_P1</td><td>TPR cap modulation, PMpreference = NPM</td><td>(0, 0)</td><td>Prect_target1 = MODEXCAP NPM Potential Power, Vrect_target1 = MODEXCAP[NPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_HPM_P1</td><td>TPR cap modulation, PMpreference = HPM</td><td>(0, 0)</td><td>Prect_target1 = MODEXCAP HPM Potential Power, Vrect_target1 = MODEXCAP[HPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_CPM_P1</td><td>TPR cap modulation, PMpreference = CPM</td><td>(0, 0)</td><td>Prect_target1 = MODEXCAP CPM Potential Power, Vrect_target1 = MODEXCAP[CPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_LPM_P2</td><td>TPR cap modulation, PMpreference = LPM</td><td>(0, 2)</td><td>Prect_target1 = MODEXCAP LPM Potential Power, Vrect_target1 = MODEXCAP[LPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_NPM_P2</td><td>TPR cap modulation, PMpreference = NPM</td><td>(0, 2)</td><td>Prect_target1 = MODEXCAP NPM Potential Power, Vrect_target1 = MODEXCAP[NPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_HPM_P2</td><td>TPR cap modulation, PMpreference = HPM</td><td>(0, 2)</td><td>Prect_target1 = MODEXCAP HPM Potential Power, Vrect_target1 = MODEXCAP[HPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_CPM_P2</td><td>TPR cap modulation, PMpreference = CPM</td><td>(0, 2)</td><td>Prect_target1 = MODEXCAP CPM Potential Power, Vrect_target1 = MODEXCAP[CPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_LPM_P3</td><td>TPR cap modulation, PMpreference = LPM</td><td>(2, 2)</td><td>Prect_target1 = min(MODECAP LPM Potential Power, 15W), Vrect_target1 = MODEXCAP[LPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_NPM_P3</td><td>TPR cap modulation, PMpreference = NPM</td><td>(2, 2)</td><td>Prect_target1 = min(MODECAP NPM Potential Power, 15W), Vrect_target1 = MODEXCAP[NPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_HPM_P3</td><td>TPR cap modulation, PMpreference = HPM</td><td>(2, 2)</td><td>Prect_target1 = min(MODECAP HPM Potential Power, 15W), Vrect_target1 = MODEXCAP[HPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_CPM_P3</td><td>TPR cap modulation, PMpreference = CPM</td><td>(2, 2)</td><td>Prect_target1 = min(MODECAP CPM Potential Power, 15W), Vrect_target1 = MODEXCAP[CPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_LPM_P4</td><td>TPR cap modulation, PMpreference = LPM<br>Do not perform Gain Measurement<br>Set MSR [AUX=0] in 128 kHz and 360 kHz negotiation phase</td><td>(3, 3)</td><td>Prect_target1 = min(MODECAP LPM Potential Power, 5W), Vrect_target1 = MODEXCAP[LPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_NPM_P4</td><td>TPR cap modulation, PMpreference = NPM<br>Do not perform Gain Measurement<br>Set MSR [AUX=0] in 128 kHz and 360 kHz negotiation phase</td><td>(3, 3)</td><td>Prect_target1 = min(MODECAP NPM Potential Power, 5W), Vrect_target1 = MODEXCAP[NPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_HPM_P4</td><td>TPR cap modulation, PMpreference = HPM<br>Do not perform Gain Measurement<br>Set MSR [AUX=0] in 128 kHz and 360 kHz negotiation phase</td><td>(3, 3)</td><td>Prect_target1 = min(MODECAP HPM Potential Power, 5W), Vrect_target1 = MODEXCAP[HPM Ref1]</td></tr><tr><td>MPP.PTX.PHY.ASK_DEMOD_CAP_CPM_P4</td><td>TPR cap modulation, PMpreference = CPM<br>Do not perform Gain Measurement<br>Set MSR [AUX=0] in 128 kHz and 360 kHz negotiation phase</td><td>(3, 3)</td><td>Prect_target1 = min(MODEXCAP CPM Potential Power, 5W), Vrect_target1 = MODEXCAP[CPM Ref1]</td></tr></table>

## 12. Compliance with communications protocol requirements

## 12.1 General Comms Test

## 12.1.1 MPP.PTX.CPX.GENCOM.MPP\_PRIORITY

Test Tools:

TPR#MPP1

## 12.1.1.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product prioritizes MPP over EPP.

## 12.1.1.2 Applicability

All MPP Power Transmitter products.

## 12.1.1.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

## Measurements:

output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.1.1.4 Test Procedure

1. Set the TPR to respond with a SIG data packet to Digital Ping 128 kHz.  
2. Set TPR to advertise MPP support in XID.  
3. Set TPR's CFG to request to enable EPP (NEG bit = 1).  
4. Expect the PTx to send an FSK MPP Pattern and the system to go to MPP negotiation phase.

## 12.1.1.5 Test Result

## Pass:

The test passes if and only if the PTxDUT enables the requested power profile by the receiver, correctly prioritising MPP over EPP by sending FSK MPP Pattern.

## Fail:

The test fails if any of the conditions above are not met.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.2 Ping/Configuration Phase Tests

## 12.2.1 MPP.PTX.CPX.PNG.RX\_IDENTIFICATION.TC1

## 12.2.1.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product identifies the Power Receiver correctly and proceeds to requested operation mode.

![](images/974045c4760ccb606208baea265f5ce6543c65e689858466d18482b0a96c21ae.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
  A["Device Placement"] --> B["128KHz Digital Ping"]
  B --> C["Receive SIG, ID/XID"]
  C --> D["PRx Advertised MPP Support?"]
  D -->|Yes| E["MPP-Restricted Requested?"]
  E -->|Yes| F["Comms established using Qi_HB_Low DP level ?"]
  F -->|Yes| G["Remove Power Signal"]
  G --> H["Set Frequency to 360Khz"]
  H --> I["Proceeds to 360KHz Digital Ping"]
```
</details>

## 12.2.1.2 Applicability

All MPP Power Transmitter products

## 12.2.1.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

## Measurements:

l output of FSK demodulator  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.2.1.4 Test Procedure

1. Let the TPR respond to digital pings.  
2. At Digital Ping 128 kHz, set the TPR to request  MPP restricted mode by  sending XID Restricted bit set to $" 1 "$ .  
3. The PTxDUT is expected to remove power.

## 12.2.1.5 Test Result

## Pass:

The test passes if the PTxDUT removes the power signal as indicated by $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ dropping below the 200 mV (pk-pk) level after identifying MPP PRx requests restricted mode.

## Fail:

The test fails if any of the conditions above are not met.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.2.2 MPP.PTX.CPX.PNG.RX\_IDENTIFICATION.TC2

## 12.2.2.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product identifies the Power Receiver correctly and proceeds to requested operation mode.

![](images/a32bdf675042f9eb9c991a2a5ed85cef042439e2ed2be8c82038b6f514fe0090.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
  A["360KHz Digital Ping"] --> B["Receive SIG, ID/XID"]
  B --> C["PRx Advertised MPP Support?"]
  C -->|Yes| D["MPP-Restricted Requested?"]
  C -->|No| E["Proceeds to Restricted Mode"]
  D -->|Yes| F["Receive CFG packet"]
  F --> G["Proceeds to Restricted Mode"]
```
</details>

## 12.2.2.2 Applicability

All MPP Power Transmitter products

## 12.2.2.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

## Measurements:

l  output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.2.2.4 Test Procedure

NOTE: This test is a continuation of MPP.PTX.CPX.PNG.RX\_IDENTIFICATION.TC1.

1. PTx is expected to proceed to Digital Ping at 360 kHz.  
2. At Digital Ping 360 kHz, set TPR to request  MPP restricted mode by sending XID Restricted bit set to "1".  
3. Set TPR to send CFG packet.  
4. Expect the system to go to Restricted MPP.

## 12.2.2.5 Test Result

## Pass:

The test passes if and only if the Power Transmitter Product proceeds to MPP Restricted Mode as indicated by the absence FSK MPP pattern response to the CFG packet operating at 360 kHz frequency.

## Fail:

The test fails if the Power Transmitter Product does NOT proceed to MPP Restricted Mode.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.2.3 MPP.PTX.CPX.PNG.RX\_IDENTIFICATION.TC3

## 12.2.3.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product identifies the Power Receiver correctly and proceeds to requested operation mode.

![](images/7df10800851f97e9c30c69ef7f77d15c570f03ce1fc35de73060c29ace54e78c.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
  A["Device Placement"] --> B["128KHz Digital Ping"]
  B --> C["Receive SIG, ID/XID"]
  C --> D["PRx Advertised MPP Support?"]
  D -->|Yes| E["MPP-Restricted Requested?"]
  E -->|No| F["Receive CFG packet"]
  F --> G["Comms established using Qi_HB_Low DP level ?"]
  G -->|Yes| H["Send FSK MPP Pattern"]
  H --> I["Proceeds to MPP Negotiation Phase"]
```
</details>

## 12.2.3.2 Applicability

All MPP Power Transmitter products

## 12.2.3.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.2.3.4 Test Procedure

1. Let the TPR respond to Digital Ping 128 kHz.  
2. Set the TPR to request MPP Full Mode by sending XID restricted bit set to "0".  
3. Expect the PTxDUT to send an FSK MPP Pattern and the system to go to MPP negotiation phase.

## 12.2.3.5 Test Result

## Pass:

The test passes if and only if PTxDUT sends a FSK MPP pattern to signify entrance to MPP 128 kHz Negotiation Phase.

## Fail:

The test fails if the PTxDUT does NOT send a FSK MPP pattern.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.2.4 MPP.PTX.CPX.PNG.RX\_IDENTIFICATION.TC4

## 12.2.4.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product identifies the Power Receiver correctly and proceeds to requested operation mode.

![](images/e66ce1480fe3bcd21337cd823481bd871b15466bd63802ea8f810c7af5d309f3.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph TD
  A["360KHz Digital Ping"] --> B["Receive SIG, ID/XID"]
  B --> C["PRx Advertised MPP Support?"]
  C -->|Yes| D["MPP-Restricted Requested?"]
  D -->|No| E["Receive CFG packet"]
  E --> F["Comms established using Qi_HB_Low DP level ?"]
  F -->|Yes| G["Send FSK MPP Pattern"]
  G --> H["Proceeds to MPP Negotiation Phase"]
```
</details>

## 12.2.4.2 Applicability

All MPP Power Transmitter products.

## 12.2.4.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

## Measurements:

l output of FSK demodulator  
l measure time interval treping

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.2.4.4 Test Procedure

NOTE: This test is a continuation of MPP.PTX.CPX.PNG.RX\_IDENTIFICATION.TC3.

1. During the Negotiation phase at 128 kHz, set the TPR to send SRQ/freqsel = 360 kHz, SRQ/rep = 12.  
2. The PTxDUT is expected to ACK this.  
3. Set the TPR to send SRQ/en and after PTx replies with an ACK, TPR is to send EPT/rep.  
4. The PTxDUT is expected to remove power and reping at 360 kHz after $\mathrm { t _ { r e p i n g } } = 2 . 4 s \pm 2 0 \% .$  
5. Let the TPR respond to Digital Ping 360 kHz.  
6. Set the TPR to request MPP Full Mode by sending XID restricted bit set to "0".  
7. Expect the PTx to send an FSK MPP Pattern and the system to go to MPP negotiation phase.

## 12.2.4.5 Test Result

## Pass:

The test passes if and only if the PTxDUT repings after $1 . 9 2 \ s \leq \mathrm { t _ { r e p i n g } } \leq 2 . 8 8$ s in step 4 and in step 7 sends a FSK MPP pattern to signify entrance to MPP 360 kHz Negotiation Phase.

## Fail:

The test fails if PTxDUT does NOT satisfy the conditions above.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.2.5 MPP.PTX.CPX.PNG.T\_NOPOWER

## 12.2.5.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product uses the correct No Power Signal Window tnopower.

## 12.2.5.2 Applicability

All MPP Power Transmitter products.

## 12.2.5.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

## Measurements:

l  output of FSK demodulator  
l time interval tnopower  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.2.5.4 Test Procedure

1. Set the TPR NOT respond to Digital Ping 128 kHz.  
2. At intervals, let the PTxDUT send another Digital ping 128 kHz.  
3. Measure the time interval $\mathrm { t _ { n o p o w e r } }$ from $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ dropping below the 200 mV (pk-pk) level to until uro $\geq 7 ~ \mathrm { V }$ (pk-pk) level.  
See illustration below.

![](images/cbde8632b6b1599f9dda5a698e802752de53a30f9dbd865df9235f72bc92aeaf.jpg)

<details>
<summary>text_image</summary>

digital ping
t_nopower
digital ping
</details>

## 12.2.5.5 Test Result

## Pass:

The test passes if and only if all measured $\mathrm { t _ { n o p o w e r } } \geq 5 0 \mathrm { m s } .$ .

## Fail:

The test fails if measured $\mathrm { t _ { n o p o w e r } } < 5 0 \mathrm { m s } .$

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.2.6 MPP.PTX.CPX.PNG.T\_NOPOWER\_RESET

## 12.2.6.1 Purpose

The purpose of this test is to verify that a Power Transmitter provides sufficient time for a Power Receiver to reset itself after removing the Power Signal.

## 12.2.6.2 Applicability

All MPP Power Transmitter products.

## 12.2.6.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

Default.

## Measurements:

l output of FSK demodulator  
l time interval tnopower  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.2.6.4 Test Procedure

1. Set the TPR to stop sending data packets after the ID data packet.  
2. Measure the time interval $\mathfrak { t } _ { \mathrm { n o p o w e r } }$ from $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ dropping below the 200 mV (pk-pk) level for the first time after ceasing to send data packets, until $\mathrm { U } _ { \mathrm { r } 0 } \geq 7 ~ \mathrm { V }$ (pk-pk) level. See illustration below.

![](images/339e351f9b5e7f38fd3f6e68324b312311672923698c561f8032fdd8f463acd1.jpg)

<details>
<summary>text_image</summary>

Shutdown
t_nopower
digital ping
</details>

## 12.2.6.5 Test Result

## Pass:

The test passes if and only if all measured $\mathrm { t _ { n o p o w e r } } \geq 5 0 \mathrm { m s }$

## Fail:

The test fails if measured $\mathrm { t _ { n o p o w e r } } < 5 0 \mathrm { m s } .$

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.2.7 MPP.PTX.CPX.PNG.DP\_LEVEL\_ERROR

## 12.2.7.1 Purpose

The Purpose of this test is to verify that the Power Transmitter set internal error status correctly.

## 12.2.7.2 Applicability

All MPP Power Transmitter products.

## 12.2.7.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

Stop sending data packets after the ID data packet.

## Measurements:

l output of FSK demodulator  
l rectifier voltage

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.2.7.4 Test Procedure

1. Set the TPR not to respond to first Digital Ping at 128 kHz.

NOTE: Although the TPR is set not to respond to the first Digital Ping, the test tool shall still use the Signal Strength Value of the first Digital Ping as part of the Active Referencing procedure (see Section 3.5.1, Active Referencing using Signal Strength ).

2. The PTxDUT is expected to send another Digital Ping at 128 kHz.  
3. This time set TPR to send SIG ,ID, MPP-XID and CFG.  
4. If the PTxDUT sends a MPP or ACK after CFG, then test is finished.  
5. If the PTxDUT sends a NAK after CFG, then at Negotiation Phase at 128 kHz, set TPR to send a GET[Error Status].

## 12.2.7.5 Test Result

## Pass:

The test passes if and only if the PTxDUT sends an NAK respond after CFG and replies PTx Error Status:value=1 to TPR's GET[Error Status]

## OR

if PTx sends an MPP respond after CFG.

## Fail:

The test fails if above conditions are not met or if PTx sends an ACK respond after CFG.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.2.8 MPP.PTX.CPX.PNG.VMC.MPP.001

## 12.2.8.1 Purpose

The purpose of this test is to verify that a MPP Power Transmitter accepts any value greater than or equal to 2.0 in the Version field, and any value in the Manufacturer Code field of the ID data packet, then operates using the Magnetic Protocol.

## 12.2.8.2 Applicability

All MPP Power Transmitter Products.

## 12.2.8.3 Setup

## 12.2.8.3.1 Test Tools

TPR#MPP1

## 12.2.8.3.2 Measurements

None.

## 12.2.8.3.3 Differences from the default configuration

l Set Major Version as 2 and Minor Version as 0 of ID data packet  
l Set the Manufacturer Code in the ID data packet to a randomly generated value, but not equal to 0x0000, 0x0024, 0x010E, 0xCACA or 0xFFFF

## 12.2.8.3.4 Positioning

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.2.8.4 Test procedure

1. Mate the PTxDUT and TPR.  
2. Let the TPR respond to Digital Ping 128 kHz.  
3. Set the TPR to request MPP full mode by sending the XID data packet with the restricted bit set to "0".  
4. Expect the PTxDUT to send an FSK MPP pattern and the system to go to MPP negotiation phase.  
5. Proceed to 360 kHz power transfer phase and wait for 5 seconds.

## 12.2.8.5 Test results

## 12.2.8.5.1 Pass

The test passes if a response to at least one PLA data packet is received within 3 seconds from the 360 kHz Digital Ping.

## 12.2.8.6 Additional Tests

Apart from differences in the values used in the ID data packets, the tests listed in the table below are identical to test MPP.PTX.CPX.PNG.VMC.MPP.001.

<table><tr><td>Test</td><td>Major Version</td><td>Minor Version</td><td>Manufacturer Code</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.002</td><td>2</td><td>1</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.003</td><td>Randomly generated †</td><td>Randomly generated</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.004</td><td>Randomly generated †</td><td>Randomly generated</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.005</td><td>2</td><td>2</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.006</td><td>2</td><td>3</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.007</td><td>3</td><td>0</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.008</td><td>3</td><td>1</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.009</td><td>15</td><td>15</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.010</td><td>2</td><td>4</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.011</td><td>2</td><td>5</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.012</td><td>3</td><td>2</td><td>Randomly generated*</td></tr><tr><td colspan="4">*Do not use the following values: 0x0000, 0x0024,0x010E, 0xCACA and 0xFFFF.† Do not use 0 and 1</td></tr></table>

## 12.2.9 MPP.PTX.CPX.PNG.VMC.MPP.013

## 12.2.9.1 Purpose

The purpose of this test is to verify that a MPP Power Transmitter accepts any value greater than or equal to 2.2 in the Version field, and any value in the Manufacturer Code field of the ID data packet, then operates using the Magnetic Protocol.

## 12.2.9.2 Applicability

l All MPP15 PTx products  
l All MPP25 PTx products

## 12.2.9.3 Setup

## 12.2.9.3.1 Test Tools

TPR#MPP4

## 12.2.9.3.2 Measurements

None.

## 12.2.9.3.3 Differences from the default configuration

l Set Major Version as 2 and Minor Version as 2 of ID data packet  
l Set the Manufacturer Code in the ID data packet to a randomly generated value, but not equal to 0x0000, 0x0024, 0x010E, 0xCACA or 0xFFFF

## 12.2.9.3.4 Positioning

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.2.9.4 Test procedure

1. Mate the PTxDUT and TPR.  
2. Let the TPR respond to Digital Ping 128 kHz.  
3. Set the TPR to request MPP full mode by sending the XID data packet with the restricted bit set to "0".  
4. Expect the PTxDUT to send an FSK MPP pattern and the system to go to MPP negotiation phase.  
5. Proceed to 360 kHz power transfer phase and wait for 5 seconds.

## 12.2.9.5 Test results

## 12.2.9.5.1 Pass

The test passes if a response to at least one PLA\_2 data packet is received within 5 seconds from the 360 kHz Digital Ping.

## 12.2.9.6 Additional Tests

Apart from differences in the values used in the ID data packets, the tests listed in the table below are identical to test MPP.PTX.CPX.PNG.VMC.MPP.013.

<table><tr><td>Test</td><td>Major Version</td><td>Minor Version</td><td>Manufacturer Code</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.014</td><td>Randomly generated †</td><td>Randomly generated</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.015</td><td>Randomly generated †</td><td>Randomly generated</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.016</td><td>2</td><td>3</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.017</td><td>3</td><td>0</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.018</td><td>3</td><td>1</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.019</td><td>15</td><td>15</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.020</td><td>2</td><td>4</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.021</td><td>2</td><td>5</td><td>Randomly generated*</td></tr><tr><td>MPP.PTX.CPX.PNG.VMC.MPP.022</td><td>3</td><td>2</td><td>Randomly generated*</td></tr><tr><td colspan="4">*Do not use the following values: 0x0000, 0x0024, 0x010E, 0xCACA and 0xFFFF.† The Major Version.Minor Version shall be 2.2 or higher.</td></tr></table>

## 12.3 Negotiation Phase Tests

## 12.3.1 MPP.PTX.CPX.NEG.ERROR\_STATUS.TC1

## 12.3.1.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product does not allow misbehaving PRx to enter Power Transfer Phase when it has Error Status: value 1.

![](images/508c65706e34921c8d0e72294cf0aed568d2f9ee4fe328e579eb0312f72004b6.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["CFG"] --> B["NAK"]
    B -.-> C["SRQ/en"]
    C -.-> D["NAK"]
  D --> E["tterminate"]
  E --> F["Power Transfer Phase is not allowed"]
```
</details>

## 12.3.1.2 Applicability

All MPP Power Transmitter products.

## 12.3.1.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

None.

## Measurements

l output of FSK demodulator  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l time interval tterminate

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.1.4 Test Procedure

1. Set the TPR not to respond to first Digital Ping at 128 kHz.

NOTE: Although the TPR is set not to respond to the first Digital Ping, the test tool shall still use the Signal Strength Value of the first Digital Ping as part of the Active Referencing procedure (see Section 3.5.1, Active Referencing using Signal Strength ).

2. The PTxDUT is expected to send another Digital Ping at 128 kHz.  
3. This time set TPR to send SIG,ID,MPP-XID and CFG.  
4. If the PTxDUT sends a MPP or ACK after CFG, then test is finished.  
5. If the PTxDUT sends a NAK after CFG, then at Negotiation Phase at 128 kHz, set TPR to send a GET[Error Status].  
6. After receiving the PTx Error status, set the TPR to terminate the negotiation by sending SRQ/en.  
7. The PTxDUT is expected to respond with NAK and then remove power signal.

## 12.3.1.5 Test Result

## Pass:

The test passes if and only if the PTxDUT replies PTx Error Status: value = 1 to TPR's GET[Error Status] and sends an FSK-NAK respond to TPR's SRQ/en and then terminate the Power signal in $\mathrm { t } _ { \mathrm { t e r m i n a t e } } \leq 2 8 \mathrm { m s } .$ .

## OR

if the PTxDUT replies PTx Error Status:value=1 to TPR's GET[Error Status] and then terminate the Power signal in $\mathrm { t _ { t e r m i n a t e } } \leq$ 28ms after receiving EPT/rst from TPR.

## OR

if the PTxDUT sends an MPP respond after CFG.

## Fail:

The test fails if above conditions are not met or if the PTx sends an ACK respond after CFG.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.1.6 Additional Tests

Repeat MPP.PTX.CPX.NEG.ERROR\_STATUS.TC1 except steps 9 and 10 changes, details in the table below.

<table><tr><td>Test Name</td><td>steps 7 &amp; 8</td></tr><tr><td>MPP.PTX.CPX.NEG.ERROR_STATUS.TC2</td><td>7. After receiving the PTx Error status, set the TPR to terminate negotiation by sending EPT/rst.<br>8. PTx is expected to remove power signal within  $t_{terminate}$ .</td></tr></table>

## 12.3.2 MPP.PTX.CPX.NEG.ERROR\_STATUS\_RESET

## 12.3.2.1 Purpose

The purpose of this test is to verify that the Power Transmitter product clears its error status if it decides to remove the power signal. This is a complementary ("negative") test case for the feature "Entering Negotiation Phase With Error Status" specified in the MPP Communications Protocol book.

## 12.3.2.2 Applicability

All MPP Power Transmitter products.

## 12.3.2.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

None.

## Measurements:

l output of FSK demodulator  
l Vrect\_ping1 $\mathrm { V _ { r e c t \_ p i n g 1 } }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.2.4 Test Procedure

1. Set the TPR not to respond to a first Digital Ping at 128 kHz.  
NOTE: Although the TPR is set not to respond to the first Digital Ping, the test tool shall still use the Signal Strength Value of the first Digital Ping as part of the Active Referencing procedure (see Section 3.5.1, Active Referencing using Signal Strength ).  
2. The PTxDUT is expected to send another Digital Ping at 128 kHz.  
3. Set the TPR to respond to a second Digital Ping with SIG, ID, MPP-XID and CFG packets.  
4. If the PTxDUT sends a MPP or ACK response (after CFG), this test is finished.  
5. If the PTxDUT responds with a NAK, set the TPR to send a GET[PTx Error Status] packet during Negotiation Phase at 128 kHz.  
6. Set the TPR to send an SRQ/en packet (terminate negotiation) after receiving the ERR (0x01) packet.  
7. Determine if the PTxDUT responds with NAK, then removes the power signal, and then goes to Ping Phase at 128 kHz.  
8. After power signal removal, set the TPR to respond to the next Digital Ping with SIG, ID, MPP-XID and CFG packets.  
9. Record the PTxDUT response after CFG. Test is finished.

## 12.3.2.5 Test Result

## Pass:

The test passes if and only if:

## EITHER

l after completing step 4 the PTxDUT sends an MPP or ACK response (after CFG)

## OR

l the PTxDUT satisfies all of the following:

1. After completing step 4 the PTx sends a NAK response (after CFG)  
2. After completing step 6, the PTx sends an ERR (0x01) packet with a value of Error <> 0  
3. After completing step 7, the PTx sends a NAK response, then removes the power signal, and then goes to Ping Phase at 128 kHz  
4. After completing step 9, the PTx sends an MPP response (after CFG)

## Fail:

The test fails if the above conditions are not met.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.3 MPP.PTX.CPX.NEG.ENTRY\_INIT

## 12.3.3.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product returns to initial state and does not store any memory of previous negotiation.

## 12.3.3.2 Applicability

All MPP Power Transmitter products

## 12.3.3.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.3.4 Test Procedure

1. Let the TPR respond to Digital Ping 128 kHz.  
2. Let the system proceed to negotiation phase.  
3. Take note of SRQ/en count, call this number SRQ Count1.  
4. Remove the TPR from the PTx surface.  
6. Let the system proceed to negotiation phase.  
7. Take note of SRQ/en count, call this number SRQ Count2.

5. Place the TPR back on the PTxDUT after 5 seconds (and no later than 10 seconds) and let it respond to Digital Pings.

## 12.3.3.5 Test Result

## Pass:

The test passes if and only if PTxDUT successfully initialises the power contract elements to their default values by checking that SRQ Count1 = SRQ Count2.

## Fail:

The test fails if SRQ Count1 ≠ SRQ Count2.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.4 MPP.PTX.CPX.NEG.MAX\_NEGOTIABLE\_POWER

## 12.3.4.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product reports the maximum negotiable power level in the Power Transmitter Extended Capabilities (ECAP) packet.

## 12.3.4.2 Applicability

All MPP Power Transmitter products

## 12.3.4.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.4.4 Test Procedure

1. At Digital Ping 360 kHz, let the system continue to MPP Negotiation Phase.  
2. Set the TPR to GET request the Power Transmitter Extended Capabilities(PTx ECAP).  
3. Set the TPR to select power level equal to Negotiable Load Power using SRQ/egpl.  
4. The PTxDUT is expected to ACK TPR's SRQ/egpl.

## 12.3.4.5 Test Result

## PASS:

The test passes if and only if both of the following are true:

l The PTxDUT allows the TPR to negotiate the negotiable load power reported in ECAP Packet by replying ACK to the TPR selected power level.  
l The PTxDUT Potential Load Power is the same value provided on the self-declaration form.

## 12.3.5 MPP.PTX.CPX.NEG.PHASE\_ENTRY\_FSK.TC1

## 12.3.5.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product proceeds to Negotiation Phase with 128 cycles FSK.

## 12.3.5.2 Applicability

All MPP Power Transmitter products

## 12.3.5.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.5.4 Test Procedure

1. At Digital Ping 128 kHz, set the TPR to request MPP Full Mode by XID restricted bit set to "0".  
2. Let the system continue to MPP Negotiation Phase.  
3. Set the TPR to send GET request PTx XID upon entering Negotiation phase.  
4. Measure full FSK packet and check how many cycles it takes per bit.  
5. Set the TPR to send SRQ/freqsel= 360 kHz, which PTx is expected to ACK.  
6. Set the TPR to send SRQ/en and after PTx ACKs this, set TPR to send EPT/rep.  
7. The PTxDUT is expected to reping at 360 kHz.

## 12.3.5.5 Test Result

## PASS:

The test passes if and only if each bit is encoded in 128 cycles length for all received FSK packets.

## FAIL:

The test fails if each bit is NOT encoded in 128 cycles.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.5.6 Additional Test

Continuing from step 7 of MPP.PTX.CPX.NEG.PHASE\_ENTRY\_FSK.TC1

Repeat the test procedure steps#1-5 only this time, step#1 is in the Target Digital Ping in the table below. The Pass/Fail criteria are the same.

<table><tr><td>Test Name</td><td>Target Digital Ping</td></tr><tr><td>MPP.PTX.CPX.NEG.PHASE_ENTRY_FSK.TC2</td><td>Digital Ping 360 kHz</td></tr></table>

## 12.3.6 MPP.PTX.CPX.NEG.PING\_REENTRY\_FSK.TC1

## 12.3.6.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product resets to FSK 512 cycles when re-entering Ping Phase.

## 12.3.6.2 Applicability

All MPP Power Transmitter products

## 12.3.6.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.6.4 Test Procedure

1. At Digital Ping 128 kHz, set the TPR to request MPP Full Mode by sending XID restricted bit set to "0".  
2. Let the system continue to MPP Negotiation Phase.  
3. Set the TPR to send GET request PTx XID upon entering Negotiation phase.  
4. Set system to go back to Ping phase by muting TPR for 600 ms after receiving GET request PTx XID reply from the PTxDUT.  
5. The PTxDUT is expected to remove power signal and get the system back to Ping Phase.  
6. Check the PTxDUT's bit lengths for the full FSK MPP pattern.  
7. Set the TPR to send SRQ/freqsel= 360 kHz, which PTx is expected to ACK.  
8. Set the TPR to send SRQ/en and after PTx ACKs this, set TPR to send EPT/rep.  
9. The PTxDUT is expected to reping at 360 kHz.

## 12.3.6.5 Test Result

## PASS:

The test passes if and only if after re-ping, the PTxDUT sends FSK MPP pattern with each bit length = 512 cycles length.

## FAIL:

The test fails if after re-ping, the PTxDUT sends FSK MPP pattern with each bit length ≠ 512 cycles length.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.6.6 Additional Test - MPP.PTX.CPX.NEG.PING\_REENTRY\_FSK.TC2

Continuing from step 9 of MPP.PTX.CPX.NEG.PING\_REENTRY\_FSK.TC1:

1. At Digital Ping 360 kHz, set the TPR to request MPP Full Mode by sending XID restricted bit set to "0".  
2. Let the system continue to MPP Negotiation Phase.  
3. Set the TPR to send GET request PTx XID upon entering Negotiation phase.  
4. Set system to go back to Ping phase by muting TPR for 600 ms after receiving GET request PTx XID reply from the PTxDUT.  
5. The PTxDUT is expected to remove power signal and get the system back to Ping Phase.  
6. Check the PTxDUT's bit lengths for the full FSK MPP pattern.

The Pass/Fail criteria are the same.

## 12.3.7 MPP.PTX.CPX.NEG.FSK\_TRESPONSE.TC1

## 12.3.7.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product responds timely to data-request data packets.

## 12.3.7.2 Applicability

All MPP Power Transmitter products

## 12.3.7.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

## Measurements:

l output of FSK demodulator  
l time interval tresponse

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.7.4 Test Procedure

1. At Digital Ping 128 kHz, let the system continue to MPP Negotiation Phase.  
2. Log the PTx data packets from FSK demodulator.  
3. Measure the time intervals $\mathrm { t _ { r e s p o n s e } }$ from each data-request data packet in the negotiation phase (or any retry thereof) to the start of the directly following the PTx data packet. Figure below illustrate timing measurement.  
4. Set the TPR to send SRQ/freqsel= 360 kHz, which the PTxDUT is expected to ACK.  
5. Set the TPR to send SRQ/en and after the PTxDUT ACKs this, set TPR to send EPT/rep.  
6. The PTxDUT is expected to reping at 360 kHz.

## 12.3.7.5 Test Result

## PASS:

The test passes if and only if measured time intervals satisfy 3 ms $\leq \mathrm { t } _ { \mathrm { r e s p o n s e } } \leq 1 0$ ms.

## FAIL:

The test fails if the above conditions are not met.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.7.6 Additional Test - MPP.PTX.CPX.NEG.FSK\_TRESPONSE.TC2

This test continues from step 6 of MPP.PTX.CPX.NEG.FSK\_TRESPONSE.TC1.

Repeat the test procedure from steps 1-3 with a digital ping at 360 kHz.

The Pass/Fail criteria remain the same.

## 12.3.8 MPP.PTX.CPX.NEG.FREQ\_SEL

## 12.3.8.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product is able to Switch the operating frequency at MPP Full Mode if a change was requested by the Power Receiver.

## 12.3.8.2 Applicability

All MPP Power Transmitter products

## 12.3.8.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

## Measurements:

l output of FSK demodulator  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l Operating Frequency $\displaystyle ( \mathrm { f } _ { \mathrm { o p } } )$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.8.4 Test Procedure

1. Let the TPR respond to digital pings.  
2. At Digital Ping 128 kHz, set the TPR to request MPP Full Mode by  XID Restricted bit set to $" 0 "$  
3. Measure the operating frequency, $\mathrm { f _ { 0 p 1 } }$  
4. After receiving FSK MPP pattern, set TPR to send using SRQ/freqsel=360 kHz.  
5. After the PTxDUT ACKs SRQ/freqsel, set TPR to send a SRQ/en to be ACK by PTx  and $\mathrm { E P T / r e }$ .  
6. The PTxDUT is expected to remove power power signal then re-configure to requested frequency and then do digital ping at 360 kHz.  
7. Measure the new operating frequency, $\mathrm { f } _ { \mathsf { o p } 2 }$

## 12.3.8.5 Test Result

## PASS:

The test passes if and only if the PTxDUT was able to switch to requested operating frequency $\mathrm { f } _ { \mathrm { o p } 2 } { = } 3 6 0$ kHz but with the changes only taking effect after receiving EPT/rep packet as confirmed by comparing $\mathrm { f } _ { \tt o p 2 }$ to $\bar { \mathrm { f } } _ { \mathrm { o p } 1 } { = } 1$ 28 kHz.

## FAIL:

The test fails if the above conditions are not met.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.9 MPP.PTX.CPX.NEG.MIN\_NEG\_FLOW.TC1

## 12.3.9.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product is able to properly handle PRx negotiation packets.

## 12.3.9.2 Applicability

All MPP Power Transmitter products

## 12.3.9.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

Default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.9.4 Test Procedure

1. Let the TPR respond to digital pings.  
2. At Digital Ping 128 kHz, let the TPR request MPP Full Mode by sending XID Restricted bit set to "0".  
3. During the 128 kHz negotiation phase, let the TPR request a frequency change to 360 kHz using SRQ/freqsel.  
4. Let the TPR send an SRQ/en data packet.  
5. Let the TPR send an EPT/rep data packet.  
6. At Digital Ping 360 kHz, let the TPR request MPP Full Mode by sending an XID data packet with the Restricted bit set to ZERO.  
7. During the 360 kHz negotiation phase, let the TPR send a GET[PTx XID] request.

## 12.3.9.5 Test Result

## PASS:

The test passes if and only if the following conditions are true:

1. When the TPR sends an SRQ/freqsel data packet, it receives an ACK response.  
2. When the TPR sends an SRQ/en data packet, it receives an ACK response.  
3. When the TPR sends an EPT/rep data packet, the PTxDUT removes the power signal and restarts the Digital Ping at 360 kHz.  
4. When the TPR sends a GET[PTx XID] request, it receives an XID data packet.

## FAIL:

The test fails if the above conditions are not met.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.9.6 Additional Tests

The tests listed below involve letting the TPR send the following data packets after step 7 of the MPP.PTX.CPX.NEG.MIN\_NEG\_FLOW.TC1 test procedure.

<table><tr><td>Test Name</td><td>TPR packet to send</td><td>Comments</td></tr><tr><td>MPP.PTX.CPX.NEG.MIN_NEG_FLOW.TC2</td><td>ECAP</td><td>expect PTx to reply with ACK</td></tr><tr><td>MPP.PTX.CPX.NEG.MIN_NEG_FLOW.TC3</td><td>GET request for the PTx PLAP</td><td>expect PTx to reply with its PLAP</td></tr><tr><td>MPP.PTX.CPX.NEG.MIN_NEG_FLOW.TC4</td><td>GET request for the PTx ECAP</td><td>expect PTx to reply with its ECAP</td></tr></table>

## 12.3.10 MPP.PTX.CPX.NEG.PCP.TC1

## 12.3.10.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product responds appropriately to the Power Control Profile requested by the Power Receiver.

## 12.3.10.2 Applicability

All MPP Power Transmitter products

## 12.3.10.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

## Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>4</td><td>3</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.10.4 Test Procedure

1. At Digital Ping 360 kHz, let the system continue to MPP Negotiation Phase.  
2. Set the TPR request to enable the low-K strict power control profile by sending SRQ/pcp B1/b0 = ONE( Low-K) upon entering Negotiation phase.

## 12.3.10.5 Test Result

## Pass

The test passes if and only if the PTxDUT replies either ACK or NAK to SRQ/pcp B1/b0 = ONE requested by TPR.

## Fail

The test fails if the above conditions are not met.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.10.6 Additional Test - MPP.PTX.CPX.NEG.PCP.TC2

This test is identical to MPP.PTX.CPX.NEG.PCP.TC1 apart from the following modifications:

## Test Procedure

In Step 3, set SRQ/pcp B1/b0 = ZERO upon entering Negotiation phase.

## Pass

The test passes if and only if the PTxDUT replies ACK to SRQ/pcp B1/b0 = ZERO requested by the TPR.

NOTE: A NAK response indicates that the PTxDUT will not change its operation due to low-k profile.

## 12.3.11 MPP.PTX.CPX.NEG.PCH.TC1

## 12.3.11.1 Purpose

The purpose of this test is to verify that the PTxDUT responds appropriately to the Power Control Hold-off (SRQ/pch) requested by the TPR.

## 12.3.11.2 Applicability

All MPP power transmitter products.

## 12.3.11.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

Default.

Measurements:

Output of the FSK demodulator.

Position (state spacing) Requirement

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.11.4 Test Procedure

1. At Digital Ping 360 kHz, let the system continue to the negotiation phase.  
2. Set the TPR request to set PCH to 20 ms by sending SRQ/pch upon entering the negotiation phase, which the PTxDUT is expected to ACK.  
3. Set the TPR to send SRQ/en with the correct count.

## 12.3.11.5 Test Result

## Pass

The test passes if and only if:

l The PTxDUT responds to SRQ/en with ACK.  
l The PTxDUT responds to SRQ/pch with ACK

## Fail

The test fails if the above condition is not met.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.12 MPP.PTX.CPX.NEG.PCH.TC2

## 12.3.12.1 Purpose

The purpose of this test is to verify that the count value of SRQ/en does not increase if SRQ/pch remains unchanged.

## 12.3.12.2 Applicability

All MPP power transmitter products.

## 12.3.12.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

Default.

Measurements:

Output of the FSK demodulator.

Position (state spacing) Requirement

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.12.4 Test Procedure

1. At Digital Ping 360 kHz, let the system continue to the negotiation phase.  
2. Set the TPR request to set PCH to 5 ms by sending SRQ/pch upon entering the negotiation phase, which the PTxDUT is expected to ACK.  
3. Set the TPR to send SRQ/en with the count unchanged (or set count to 1).

## 12.3.12.5 Test Result

## Pass

The test passes if and only if the PTxDUT responds to SRQ/en with ACK.

## Fail

The test fails if the above condition is not met.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.13 MPP.PTX.CPX.NEG.PCH.TC3

## 12.3.13.1 Purpose

The purpose of this test is to verify that the PTxDUT responds appropriately to the Power Control Hold-off (SRQ/pch) requested by the TPR.

## 12.3.13.2 Applicability

All MPP power transmitter products.

## 12.3.13.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

Default.

Measurements:

Output of the FSK demodulator.

Position (state spacing) Requirement

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.13.4 Test Procedure

1. At Digital Ping 360 kHz, set the TPR to set the power control hold-off value to 5 ms by sending a PCH data packet after the XID packet.  
2. Set the count to 1 in the CFG data packet.  
3. Let the system proceed to the negotiation phase.  
4. Set the TPR request to set PCH to 5 ms by sending SRQ/pch upon entering the negotiation phase, which the PTxDUT is expected to ACK.  
5. Set the TPR to send SRQ/en with the count set to 2.

## 12.3.13.5 Test Result

Pass

The test passes if and only if the PTxDUT responds to SRQ/en with NAK.

Fail

The test fails if the above condition is not met.

Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.14 MPP.PTX.CPX.NEG.ILL.001

## 12.3.14.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product removes the power signal after receiving an illegal data packet.

## 12.3.14.2 Applicability

All MPP Power Transmitter products

## 12.3.14.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

default.

## Measurements:

l output of FSK demodulator  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l time interval tterminate

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.14.4 Test Procedure

1. At Digital Ping 128 kHz, let the system continue to MPP Negotiation Phase.  
2. Set the TPR to send an illegal packet: SIG during the Negotiation Phase.  
3. Measure the time interval $\mathtt { t _ { t e r m i n a t e } }$ from the end of the last illegal packet until the $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ drops below the 200 mV (pk-pk).

Use $\mathrm { t _ { t e r m i n a t e } } ^ { = 0 }$ if the coil voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ drops below 200 mV(pk-pk) level before the TPR finishes transmitting the illegal packet.

## 12.3.14.5 Test Result

## PASS:

The test passes if and only if the PTxDUT removes the power signal in tterminate ≤ 28 ms after illegal packet is received and proceed to Ping Phase.

## FAIL:

The test fails if the above conditions are not met.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.3.14.6 Additional Tests

Apart from the differences in the illegal data packets used, the test listed in the table below are identical to the test MPP.PTX.CPX.NEG.ILL.001.

<table><tr><td>Test Name</td><td>Illegal Packet</td><td>Operating Frequency</td><td>Comments</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.002</td><td>CHS</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.003</td><td>PCH</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.004</td><td>NEGO</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.005</td><td>DSR/ack</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.006</td><td>S-ADC</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.007</td><td>S-DSR</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.008</td><td>S-ADT</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.009</td><td>CFG</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.010</td><td>ID</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.011</td><td>XID</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.012</td><td>XCE</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.013</td><td>CE</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.014</td><td>PLA</td><td>128 kHz</td><td>enter negotiation from digital ping 128 kHz</td></tr></table>

Repeat the test procedure above only this time at Digital Ping 360 kHz.

To proceed to Digital Ping 360 kHz, set TPR to send SRQ/freqsel=360 kHz during negotiation at 128 kHz.

After PTx ACKs the request, set TPR to send a SRQ/en which PTx is expected to ACK and then set TPR so send an EPT/rep.

<table><tr><td>Test Name</td><td>Illegal Packet</td><td>Operating Frequency</td><td>Comments</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.015</td><td>CHS</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.016</td><td>PCH</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.017</td><td>NEGO</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.018</td><td>DSR/ack</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.019</td><td>S-ADC</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.020</td><td>S-DSR</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.021</td><td>S-ADT</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.022</td><td>CFG</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.023</td><td>ID</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.024</td><td>XID</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.025</td><td>SIG</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.026</td><td>XCE</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.027</td><td>CE</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr><tr><td>MPP.PTX.CPX.NEG.ILL.028</td><td>PLA</td><td>360 kHz</td><td>enter negotiation from digital ping 360 kHz</td></tr></table>

## 12.3.15 MPP.PTX.CPX.NEG.SRQ\_EXPECTED\_RESPONSES.TC1

## 12.3.15.1 Purpose

This test verifies the PTx responds with an FSK ACK to the following data packets outlined in Table 1.

Table 8 - Data Packets to be Verified

<table><tr><td>Requirement Number</td><td>Data Packet to be Verified</td></tr><tr><td>1</td><td>SRQ/pla[PLA_ID = 0 (Baseline PLA Format)]</td></tr><tr><td>2</td><td>SRQ/xceMethod[Control Error Calculation Method = 0 (Uncompensated)]</td></tr><tr><td>3</td><td>SRQ/pla[ID = PLA_2]</td></tr><tr><td>4</td><td>SRQ/xceGain</td></tr></table>

## 12.3.15.2 Applicability

l MPP15 Power Transmitter Products  
l MPP25 Power Transmitter Products

## 12.3.15.3 Setup

## 12.3.15.3.1 Measurements

Output of the FSK Demodulator

## 12.3.15.3.2 Differences from the default configuration

Set the TPR to send the following packets during Negotiation phase:

l $\mathrm { S R Q / p l a } [ \mathrm { P L A \_ I D } = 0$ (Baseline PLA Format)]  
l SRQ/xceMethod[Control Error Calculation Method = 0 (Uncompensated)]  
l $\mathrm { S R Q / p l a [ I D = P L A \_ 2 ] }$ BEFORE sending PLAP\_2 (PLA\_2 PRx coefficients)  
l $\mathrm { S R Q / p l a [ I D = P L A \_ 2 ] }$ AFTER sending PLAP\_2 (PLA\_2 PRx coefficients)  
l SRQ/xceGain

## 12.3.15.3.3 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.15.4 Test procedure

1. Power on the PTxDUT.  
2. Mate the PTxDUT to the TPR.  
3. Let the TPR proceed to Negotiation phase.  
4. Set the TPR to log all data packets sent during the Negotiation phase.

## 12.3.15.5 Test results

## 12.3.15.5.1 Pass

The test passes if and only if the following are met:

l PTxDUT responds with an FSK ACK to the following data packets:

l $\mathrm { S R Q / p l a } [ \mathrm { P L A \_ I D } = 0$ (Baseline PLA Format)].  
l $\mathrm { S R Q / p l a [ P L A \_ I D = P L A \_ 2 ] }$ only AFTER receiving PLAP\_2 (PLA2 PRx coefficients).  
l SRQ/xceMethod[Control Error Calculation Method = 0 (Uncompensated)]  
l SRQ/xceGain

l PTxDUT responds with an FSK NAK to:

l $\mathrm { S R Q / p l a [ P L A \_ I D = P L A \_ 2 ] }$ BEFORE receiving PLAP\_2 (PLA2 PRx coefficients).

## 12.3.16 MPP.PTX.CPX.NEG.ECAP\_CAL.TC1

## 12.3.16.1 Purpose

This test checks that ECAP[CAL] is set to ONE, advertising that Delta Ploss calibration protocol is supported.

## 12.3.16.2 Applicability

MPP25 Power Transmitter Products

## 12.3.16.3 Setup

## 12.3.16.3.1 Test Tools

TPR#MPP4

## 12.3.16.3.2 Measurements

Output of the FSK Demodulator

## 12.3.16.3.3 Differences from the default configuration

None.

## 12.3.16.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.16.4 Test procedure

1. Power on the PTxDUT.  
2. Mate the PTxDUT to the TPR.  
3. Let the TPR proceed to Negotiation phase.  
4. The test ends after the TPR receives the ECAP data packet.

## 12.3.16.5 Test results

## 12.3.16.5.1 Pass

The test passes if and only if the following are met:

l The PTx sends ECAP[CAL = ONE (Supported)]

## 12.3.17 MPP.PTX.CPX.NEG.MODECAP\_MODEXCAP.TC1

## 12.3.17.1 Purpose

This test verifies the requirements of the packet content in the MODECAP and MODEXCAP data packets, and Power Modes Spec 4, 5, 6, 7, and 8.

The test checks that the Power modes in the MODEXCAP data packet match the Power modes in the MODECAP data packet.

## 12.3.17.2 Applicability

l MPP15 Power Transmitter Products  
l MPP25 Power Transmitter Products

## 12.3.17.3 Setup

## 12.3.17.3.1 Test Tools:

TPR#MPP4

## 12.3.17.3.2 Measurements

Data packet data:

l MODECAP  
l MODEXCAP  
l GMP

## 12.3.17.3.3 Differences from the default configuration

None

## 12.3.17.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.17.4 Test procedure

1. Power on the PTxDUT  
2. Mate the PTxDUT to the TPR.  
3. Let the TPR proceed to Negotiation phase.  
4. Let the TPR send ASK GET requests for:  
l MODECAP  
l MODEXCAP  
l GMP

5. Record the PTx responses to each of the GET requests.

## 12.3.17.5 Test results

## 12.3.17.5.1 Pass

The test passes if and only if ONE of the following conditions are true:

1. MODECAP[LPM=ONE], MODECAP[NPM=ZERO], MODECAP[HPM=ZERO], MODECAP[CPM=ZERO] and ALL of following sub-conditions are true:

a. MODEXCAP[LPM Voltage Ref0] is a NON-ZERO value  
b. MODEXCAP[LPM Voltage Ref1] is a NON-ZERO value  
c. MODEXCAP[LPM Potential Load Power] is a NON-ZERO value AND ≤ 10 W  
d. All other fields in MODEXCAP are set to ZERO  
e. All fields in GMP are set to ZERO

2. MODECAP[LPM=ONE], MODECAP[NPM=ONE], MODECAP[HPM=ZERO], MODECAP[CPM=ZERO] and ALL of following sub-conditions are true:

a. MODEXCAP[LPM Voltage Ref0] is a NON-ZERO value  
b. MODEXCAP[LPM Voltage Ref1] is a NON-ZERO value  
c. MODEXCAP[LPM Potential Load Power] is a NON-ZERO value AND ≤ 10 W  
d. MODEXCAP[NPM Voltage Ref0] is a NON-ZERO value  
e. MODEXCAP[NPM Voltage Ref1] is a NON-ZERO value  
f. MODEXCAP[NPM Potential Load Power] is a NON-ZERO value  
g. All other fields in MODEXCAP are set to ZERO  
h. MODEXCAP[LPM Voltage Ref1] ≥ MODEXCAP[NPM Voltage Ref0]  
i. MODEXCAP[NPM Potential Load Power] > MODEXCAP[LPM Potential Load Power]  
j. GMP[G\_NPM\_C0] is a NON-ZERO value  
k. GMP[G\_HPM\_C0] is set to ZERO  
l. GMP[G\_CPM\_C0] is set to ZERO

3. MODECAP[LPM=ONE], MODECAP[NPM=ONE], MODECAP[HPM=ONE], MODECAP[CPM=ZERO] and ALL of following sub-conditions are true:

a. MODEXCAP[CPM Voltage Ref0] is set to ZERO  
b. MODEXCAP[CPM Voltage Ref1] is set to ZERO  
c. MODEXCAP[CPM Potential Load Power] is set to ZERO  
d. All other fields in MODEXCAP are set to a NON-ZERO value  
e. MODEXCAP[LPM Voltage Ref1] ≥ MODEXCAP[NPM Voltage Ref0]  
f. MODEXCAP[NPM Voltage Ref1] ≥ MODEXCAP[HPM Voltage Ref0]  
g. MODEXCAP[HPM Potential Load Power] > MODEXCAP[NPM Potential Load Power] > MODEXCAP[LPM Potential Load Power]  
h. MODEXCAP[LPM Potential Load Power] ≤ 10 W  
i. GMP[G\_NPM\_C0] is a NON-ZERO value  
j. GMP[G\_HPM\_C0] is a NON-ZERO value  
k. GMP[G\_CPM\_C0] is set to ZERO

4. MODECAP[LPM=ZERO], MODECAP[NPM=ZERO], MODECAP[HPM=ZERO], MODECAP[CPM=ONE] and ALL of following sub-conditions are true:

a. MODEXCAP[CPM Voltage Ref0] is a NON-ZERO value  
b. MODEXCAP[CPM Voltage Ref1] is a NON-ZERO value  
c. MODEXCAP[CPM Potential Load Power] is a NON-ZERO value  
d. All other fields in MODEXCAP are set to ZERO  
e. GMP[G\_NPM\_C0] is set to ZERO  
f. GMP[G\_HPM\_C0] is set to ZERO  
g. GMP[G\_CPM\_C0] is a NON-ZERO value

## 12.3.17.6 Additional Tests

<table><tr><td>Test Name</td><td>Setup - Power Supply</td><td>Applicability</td></tr><tr><td>MPP.PTX.CPX.NEG.MODECAP_MODEXCAP.TC1</td><td>Default</td><td>MPP15 PTx ProductsMPP25 PTx Products</td></tr><tr><td>MPP.PTX.CPX.NEG.MODECAP_MODEXCAP.TC2</td><td>External AC-DC Power Supply capable up to 9 V output</td><td>MPP15 PTx ProductsMPP25 PTx Products with support for 9 V input</td></tr><tr><td>MPP.PTX.CPX.NEG.MODECAP_MODEXCAP.TC3</td><td>External AC-DC Power Supply capable up to 5 V output</td><td>MPP15 PTx ProductsMPP25 PTx Products with support for 5 V input</td></tr></table>

## 12.3.18 MPP.PTX.CPX.NEG.SRQ\_EXPECTED\_RESPONSES.TC2

## 12.3.18.1 Purpose

The test verifies that the PTxDUT implements protocol requirements for Gain Linearization (see the MPP Communications Protocol book).

The test checks that the PTxDUT responds:

l ACK to SRQ/xceMethod[ Control error calculation method = 2 ]  
l ACK to SRQ/xceGain[G\_TARGET ≠ 0]  
l NAK to SRQ/xceGain[G\_TARGET = 0]

## 12.3.18.2 Applicability

l MPP25 Power Transmitter Products  
l MPP15 Power Transmitter Products

## 12.3.18.3 Setup

## 12.3.18.3.1 Test Tools

TPR#MPP4

## 12.3.18.3.2 Measurements

Output of the FSK demodulator

## 12.3.18.3.3 Differences from the default configuration

Set the TPR to send during Negotiation Phase:

l SRQ/xceMethod[ Control error calculation method=2 ]  
l SRQ/xceGain[ G\_TARGET = 0 ]  
l SRQ/xceGain[ G\_TARGET = default value ] (see the MPP Power Transmitter Test Tools book)

## 12.3.18.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.18.4 Test procedure

1. Power on the PTxDUT.  
2. Mate the PTxDUT to the TPR.  
3. Let the TPR proceed to 360 kHz Negotiation phase.  
4. Set the TPR to log all data packets sent during the Negotiation phase.

## 12.3.18.5 Test results

## 12.3.18.5.1 Pass

The test passes if and only if the following are met:

l PTxDUT responds with an FSK ACK to the following data packets:  
l SRQ/xceMethod[ Control error calculation method = 2 ]  
l SRQ/xceGain[ G\_TARGET = default value ]  
l PTxDUT responds with an FSK NAK to the following data packets:  
l SRQ/xceGain[ G\_TARGET = 0 ]

## 12.3.19 MPP.PTX.CPX.NEG.RESTRICTED\_PROTOCOL\_VERSION.TC1

## 12.3.19.1 Purpose

The purpose of this test is to check the following:

l When the Major Version or Minor Version is updated in the power contract, a PTx shall implement the requirements defined in that version of the specification  
l SRQ/verSel is supported by PTx that implement protocol version 2.2 or higher.

## 12.3.19.2 Applicability

l MPP15 PTx Products  
l MPP25 PTx Products

## 12.3.19.3 Setup

## 12.3.19.3.1 Test Tools

TPR#MPP4

## 12.3.19.3.2 Measurements

Output of the FSK Demodulator (TPR)

TPR Prect

## 12.3.19.3.3 Differences from the default configuration

Start TPR operation in Restricted Mode with ID[Major Version = 2, Minor Version = 0]

## 12.3.19.3.4 Positioning

(0,0) for PTxDUT.

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.19.4 Test procedure

1. Configure the TPR to run in MPP Restricted Mode  
2. Mate the PTxDUT to the TPR  
3. Let the TPR enter restricted mode power transfer phase  
4. Wait for 5 seconds.  
5. Configure the TPR to transition from restricted mode to full mode by sending NEGO  
6. At the start of the transition, let the TPR send the following sequence of data packets immediately:  
1. GET[GRQ/id]  
2. SRQ/verSel[Major Version = 2, Minor Version = 2]  
3. ECAP  
4. GET[PTx ECAP]  
5. GET[PTx PLAP]  
6. PLAP  
7. SRQ/en[Parameter=ONE]  
7. If PTxDUT replies NAK to SRQ/en, then the test ends here

8. Let the TPR send the following sequence of packets to renegotiate:

NOTE:  For data packets where specific parameters are not specified, use the default values from the power transfer contract.

1. XCE  
2. NEGO  
3. GET[XID]  
4. GET[PLAP\_2]  
5. PLAP\_2  
6. GET[MODECAP]  
7. GET[MODEXCAP]  
8. SRQ/pla [PLA\_ID=2]  
9. MSR[Preference = 1, Main Mode = Use MODECAP[1 (Nominal) or (Continuous) ], Aux = 1]  
10. SRQ/egpl[Load Power = 15 W]  
11. SRQ/rep  
12. SRQ/xceMethod  
13. SRQ/en  
14. XCE  
15. PLA\_2  
16. NEGO  
17. SRQ/pla[PLA\_ID=0]  
18. MATEDQ\_COEFF  
19. GET[MATEDQ\_RES]  
20. GET[KEST]  
21. SRQ/cloakh  
22. SRQ/cloakl  
23. SRQ/en

9. Let the TPR ramp load power to 15 W  
10. Wait until control stabilises and record PRECT as Prect\_1  
11. Let the TPR ramp up load power to the PTxDUT ECAP[Potential Load Power]

NOTE: Let the TPR follow its default behaviour with respect to power mode changes and Delta Ploss calibration.

12. Wait until control stabilises and record PRECT as Prect\_2

## 12.3.19.5 Test results

## 12.3.19.5.1 Pass

Refer to the table in the additional tests section.

12.3.19.6 Additional Tests

<table><tr><td>Test Name</td><td>Step 6.2</td><td>Pass Criteria</td></tr><tr><td>MPP.PTX.NEG.RESTRICTED_PROTOCOL_VERSION.TC1</td><td>SRQ/verSel[Major Version = 2, Minor Version = 2]</td><td>The TPR successfully completes the full mode 360 kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7 W<br>Prect_2 ≥ PTxDUT ECAP [Potential Load Power] -2%<br>In step 8.8 the PTxDUT responds ACK to SRQ/pla [PLA_ID=2]<br>In step 8.17 the PTxDUT responds NAK to SRQ/pla [PLA_ID=0]</td></tr><tr><td>MPP.PTX.NEG.RESTRICTED_PROTOCOL_VERSION.TC2</td><td>SRQ/verSel[Major Version = 2, Minor Version = 1]</td><td>The PTxDUT responds NAK or ND to SRQ/verSel<br>The PTxDUT responds NAK to SRQ/en<br>NOTE: PTxDUT may choose to interrupt power and restart from ping phase</td></tr><tr><td>MPP.PTX.NEG.RESTRICTED_PROTOCOL_VERSION.TC3</td><td>SRQ/verSel[Major Version = 2, Minor Version = 0]</td><td>The PTxDUT responds NAK or ND to SRQ/verSel<br>The PTxDUT responds NAK to SRQ/en<br>NOTE: PTxDUT may choose to interrupt power and restart from ping phase</td></tr><tr><td>MPP.PTX.NEG.RESTRICTED_PROTOCOL_VERSION.TC4</td><td>SRQ/verSel[Major Version = 2, Minor Version = 3]</td><td>The TPR successfully completes the full mode 360 kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7 W<br>Prect_2 ≥ PTxDUT ECAP [Potential Load Power] -2%<br>In step 8.8 the PTxDUT responds ACK to SRQ/pla [PLA_ID=2]<br>In step 8.17 the PTxDUT responds NAK to SRQ/pla [PLA_ID=0]</td></tr><tr><td>MPP.PTX.NEG.RESTRICTED_PROTOCOL_VERSION.TC5</td><td>SRQ/verSel[Major Version = 2, Minor Version = 4]</td><td>The TPR successfully completes the full mode 360 kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7 W<br>Prect_2 ≥ PTxDUT ECAP [Potential Load Power] -2%<br>In step 8.8 the PTxDUT responds ACK to SRQ/pla [PLA_ID=2]<br>In step 8.17 the PTxDUT responds NAK to SRQ/pla [PLA_ID=0]</td></tr><tr><td>MPP.PTX.NEG.RESTRICTED_PROTOCOL_VERSION.TC6</td><td>SRQ/verSel[Major Version = 2, Minor Version = 5]</td><td>The TPR successfully completes the full mode 360 kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7 W<br>Prect_2 ≥ PTxDUT ECAP [Potential Load Power] -2%<br>In step 8.8 the PTxDUT responds ACK to SRQ/pla [PLA_ID=2]<br>In step 8.17 the PTxDUT responds NAK to SRQ/pla [PLA_ID=0]</td></tr><tr><td>MPP.PTX.NEG.RESTRICTED_PROTOCOL_VERSION.TC7</td><td>SRQ/verSel[Major Version = 3, Minor Version = 0]</td><td>The TPR successfully completes the full mode 360 kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7 W<br>Prect_2 ≥ PTxDUT ECAP [Potential Load Power] -2%<br>In step 8.8 the PTxDUT responds ACK to SRQ/pla [PLA_ID=2]<br>In step 8.17 the PTxDUT responds NAK to SRQ/pla [PLA_ID=0]</td></tr><tr><td>MPP.PTX.NEG.RESTRICTED_PROTOCOL_VERSION.TC8</td><td>SRQ/verSel[Major Version = 3, Minor Version = 1]</td><td>The TPR successfully completes the full mode 360 kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7 W<br>Prect_2 ≥ PTxDUT ECAP [Potential Load Power] -2%<br>In step 8.8 the PTxDUT responds ACK to SRQ/pla [PLA_ID=2]<br>In step 8.17 the PTxDUT responds NAK to SRQ/pla [PLA_ID=0]</td></tr><tr><td>MPP.PTX.NEG.RESTRICTED_PROTOCOL_VERSION.TC9</td><td>SRQ/verSel[Major Version=*Randomly Generated, Minor Version=*Randomly Generated]</td><td>The TPR successfully completes the full mode 360 kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7 W<br>Prect_2 ≥ PTxDUT ECAP [Potential Load Power] -2%<br>In step 8.8 the PTxDUT responds ACK to SRQ/pla [PLA_ID=2]<br>In step 8.17 the PTxDUT responds NAK to SRQ/pla [PLA_ID=0]</td></tr>
<tr><td>MPP.PTX.NEG.RESTRICTED_PROTOCOL_VERSION.TC10</td><td>SRQ/verSel[Major Version=*Randomly Generated, Minor Version=*Randomly Generated]</td><td>The TPR successfully completes the full mode 360 kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7 W<br>Prect_2 ≥ PTxDUT ECAP [Potential Load Power] -2%<br>In step 8.8 the PTxDUT responds ACK to SRQ/pla [PLA_ID=2]<br>In step 8.17 the PTxDUT responds NAK to SRQ/pla [PLA_ID=0]</td></tr><tr><td colspan="3">*The Major Version.Minor Version shall be 2.2 or higher.</td></tr></table>

## 12.3.20 MPP.PTX.CPX.NEG.PROTOCOL\_VERSION.TC1

## 12.3.20.1 Purpose

This test checks that "When the Major Version or Minor Version is updated in the power contract, a PTx shall implement the requirements defined in that version of the specification".

SRQ/verSel is supported by PTx that implement protocol version 2.2 or higher.

## 12.3.20.2 Applicability

l MPP15 PTx Products  
l MPP25 PTx Products

## 12.3.20.3 Setup

## 12.3.20.3.1 Test Tools

TPR#MPP4

## 12.3.20.3.2 Measurements

l Output of the FSK Demodulator (TPR)  
l TPR Prect

## 12.3.20.3.3 Differences from the default configuration

Set the ID data packet to contain [Major Version=2, Minor Version=0]

## 12.3.20.3.4 Positioning

(0, 0) for PTxDUT.

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.3.20.4 Test procedure

1. Mate the PTxDUT to the TPR  
2. In the 128 kHz negotiation phase let TPR#MPP4 use the default data packet sequence of TPR#MPP1  
3. Let the TPR enter 360 kHz negotiation phase  
4. During the negotiation phase, let the TPR send the following sequence of packets immediately:

1. GET[GRQ/id]  
2. SRQ/verSel[Major Version = 2, Minor Version = 2]  
3. ECAP  
4. GET[PTx ECAP]  
5. GET[PTx PLAP]  
6. PLAP  
7. SRQ/en[Parameter=ONE]

5. If PTxDUT replies NAK to SRQ/en, then the test ends here

6. Let the TPR send the following sequence of packets to renegotiate:

1. XCE  
2. NEGO  
3. GET[XID]  
4. GET[PLAP\_2]  
5. PLAP\_2  
6. GET[MODECAP]  
7. GET[MODEXCAP]  
8. MSR[Preference = 1, Main Mode = Use MODECAP[1 (Nominal) or (Continuous) ], Aux = 1]  
9. SRQ/pla [PLA ID=2]  
10. SRQ/egpl[Load Power = 15 W]  
11. SRQ/rep  
12. SRQ/xceMethod  
13. SRQ/en  
14. XCE  
15. PLA\_2  
16. NEGO  
17. SRQ/pla[PLA\_ID=0]  
18. MATEDQ\_COEFF  
19. GET[MATEDQ\_RES]  
20. GET[KEST]  
21. SRQ/cloakh  
22. SRQ/cloakl  
23. SRQ/en

7. Let the TPR ramp load power to 15 W

8. Wait until control stabilises and record PRECT as Prect\_1

9. Let the TPR ramp up load power to the PTxDUT ECAP[Potential Load Power]

NOTE:  Let the TPR follow its default behaviour with respect to power mode changes and Delta Ploss calibration.

10. Wait until control stabilises and record PRECT as Prect\_2

## 12.3.20.5 Test results

## 12.3.20.5.1 Pass

Refer to the table in the additional tests section.

12.3.20.6 Additional Tests

<table><tr><td>Test Name</td><td>Step 3.2</td><td>Pass Criteria</td></tr><tr><td>MPP.PTX.CPX.NEG.PROTOCOL_VERSION.TC1</td><td>SRQ/verSel[Major Version = 2, Minor Version = 2]</td><td>The TPR successfully completes the 360kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7W<br>Prect_2 ≥ PTxDUT ECAP[Potential Load Power] -2%<br>In step 6.9 the PTxDUT responds ACK to SRQ/pla[PLA_ID=2]<br>In step 6.17 the PTxDUT responds NAK to SRQ/pla[PLA_ID=0]</td></tr><tr><td>MPP.PTX.CPX.NEG.PROTOCOL_VERSION.TC2</td><td>SRQ/verSel[Major Version = 2, Minor Version = 1]</td><td>The PTxDUT responds NAK or ND to SRQ/verSel<br>The PTxDUT responds NAK to SRQ/en<br>NOTE: PTxDUT may choose to interrupt power and restart from ping phase</td></tr><tr><td>MPP.PTX.CPX.NEG.PROTOCOL_VERSION.TC3</td><td>SRQ/verSel[Major Version = 2, Minor Version = 0]</td><td>The PTxDUT responds NAK or ND to SRQ/verSel<br>The PTxDUT responds NAK to SRQ/en<br>NOTE: PTxDUT may choose to interrupt power and restart from ping phase</td></tr><tr><td>MPP.PTX.CPX.NEG.PROTOCOL_VERSION.TC4</td><td>SRQ/verSel[Major Version = 2, Minor Version = 3]</td><td>The TPR successfully completes the 360kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7W<br>Prect_2 ≥ PTxDUT ECAP[Potential Load Power] -2%<br>In step 6.9 the PTxDUT responds ACK to SRQ/pla[PLA_ID=2]<br>In step 6.15 the PTxDUT responds NAK to SRQ/pla[PLA_ID=0]</td></tr><tr><td>MPP.PTX.CPX.NEG.PROTOCOL_VERSION.TC5</td><td>SRQ/verSel[Major Version = 2, Minor Version = 4]</td><td>The TPR successfully completes the 360kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7W<br>Prect_2 ≥ PTxDUT ECAP[Potential Load Power] -2%<br>In step 6.9 the PTxDUT responds ACK to SRQ/pla[PLA_ID=2]<br>In step 6.17 the PTxDUT responds NAK to SRQ/pla[PLA_ID=0]</td></tr><tr><td>MPP.PTX.CPX.NEG.PROTOCOL_VERSION.TC6</td><td>SRQ/verSel[Major Version = 2, Minor Version = 5]</td><td>The TPR successfully completes the 360kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7W<br>Prect_2 ≥ PTxDUT ECAP[Potential Load Power] -2%<br>In step 6.9 the PTxDUT responds ACK to SRQ/pla[PLA_ID=2]<br>In step 6.18 the PTxDUT responds NAK to SRQ/pla[PLA_ID=0]</td></tr><tr><td>MPP.PTX.CPX.NEG.PROTOCOL_VERSION.TC7</td><td>SRQ/verSel[Major Version = 3, Minor Version = 0]</td><td>The TPR successfully completes the 360kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7W<br>Prect_2 ≥ PTxDUT ECAP[Potential Load Power] -2%<br>In step 6.9 the PTxDUT responds ACK to SRQ/pla[PLA_ID=2]<br>In step 6.16 the PTxDUT responds NAK to SRQ/pla[PLA_ID=0]</td></tr><tr><td>MPP.PTX.CPX.NEG.PROTOCOL_VERSION.TC8</td><td>SRQ/verSel[Major Version = 3, Minor Version = 1]</td><td>The TPR successfully completes the 360kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7W<br>Prect_2 ≥ PTxDUT ECAP[Potential Load Power] -2%<br>In step 6.9 the PTxDUT responds ACK to SRQ/pla[PLA_ID=2]<br>In step 6.17 the PTxDUT responds NAK to SRQ/pla[PLA_ID=0]</td></tr><tr><td>MPP.PTX.CPX.NEG.PROTOCOL_VERSION.TC9</td><td>SRQ/verSel[Major Version=*Randomly Generated, Minor Version=*Randomly Generated]</td><td>The TPR successfully completes the 360kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7W<br>Prect_2 ≥ PTxDUT ECAP[Potential Load Power] -2%<br>In step 6.9 the PTxDUT responds ACK to SRQ/pla[PLA_ID=2]<br>In step 6.17 the PTxDUT responds NAK to SRQ/pla[PLA_ID=0]</td></tr><tr><td>MPP.PTX.CPX.NEG.PROTOCOL_VERSION.TC10</td><td>SRQ/verSel[Major Version=*Randomly Generated, Minor Version=*Randomly Generated]</td><td>The TPR successfully completes the 360kHz negotiation phase<br>The PTxDUT responds ACK to all SRQ/en<br>The TPR is able to ramp up to Prect_1<br>Prect_1 ≥ 14.7W<br>Prect_2 ≥ PTxDUT ECAP[Potential Load Power] -2%<br>In step 6.9 the PTxDUT responds ACK to SRQ/pla[PLA_ID=2]<br>In step 6.17 the PTxDUT responds NAK to SRQ/pla[PLA_ID=0]</td></tr><tr><td colspan="3">*The Major Version.Minor Version shall be 2.2 or higher.</td></tr></table>

## 12.4 Power Transfer Phase Tests

## 12.4.1 MPP.PTX.CPX.POW.XCE\_HANDLING.TC1

## 12.4.1.1 Purpose

The purpose of this test is to verify that the PTxDUT correctly handles the XCE packet.

## 12.4.1.2 Applicability

All MPP Power Transmitter products.

## 12.4.1.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load = 5 W  
l Others at default.

## Measurements:

l Output of FSK demodulator  
l The time intervals tresponse, txce\_responsetimeout  
l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.1.4 Test Procedure

1. Let the system proceed to the power transfer phase.  
2. Set the TPR to send XCE packet at $\mathrm { t _ { i n t e r v a l } } = 2 5 0 ~ \mathrm { m s } .$  
3. After the target load is reached, let the test run and wait until control stabilises.  
4. For the first 100 XCE packets, measure important time parameters to confirm if PTxDUT correctly responds to XCE packets and that correct timing was used.

## 12.4.1.5 Test Result

## PASS:

The test passes if the PTxDUTt is able to transfer power according to the XCE packet as indicated by XCE value arriving at ±3 value while power transfer goes.

## AND

95% of measured time intervals satisfy:

$$
3 \mathrm{ms} \leq t _ {\text {response}} \leq 1 0 \mathrm{ms}
$$

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.1.6 Additional Test

Apart from the differences in $\mathrm { t } _ { \mathrm { i n t e r v a l } }$ between XCE packets, the test listed in the table below are identical to the test MPP.PTX.CPX.POW.XCE\_HANDLING.TC1.

<table><tr><td>Test Name</td><td> $t_{interval}$ </td><td>Comments</td></tr><tr><td>MPP.PTX.CPX.POW.XCE_HANDLING.TC1a</td><td>1000 ms</td><td></td></tr></table>

## 12.4.2 MPP.PTX.CPX.POW.XCE\_HANDLING.TC2

## 12.4.2.1 Purpose

The purpose of this test is to verify that a PTxDUT waits until $\mathfrak { t } _ { \mathrm { x c e . } }$ \_responsetimeout + $\mathrm { t _ { d e l a y } }$ from the end of the ASK XCE before adjusting the power level.

## 12.4.2.2 Applicability

All MPP Power Transmitter products.

## 12.4.2.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=5W  
l Let the TPR regulate the power level to its target operating point.  
l Set the Control Error Value to −60 in five XCE data packets.  
l Enable the TPR to reach its target operating voltage before sending a XCE=−60 data packet

## Measurements:

l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.2.4 Test Procedure

1. Let the system proceed to the power transfer phase.  
2. After the target load is reached, measure $\mathrm { U } _ { \mathrm { r } { 0 } 1 }$ at $( 1 6 \pm 1 )$ ms before the start of each XCE = −60 data packet.  
3. Measure $\mathrm { U } _ { \mathrm { r } { 0 } 2 }$ at $( 2 1 + 5 ) = 2 6$ ms from the end of the ASK XCE = −60 data packet.

NOTE: Make sure to ignore the spurious transition in the communications signal following the XCE data packets with respect to the timing of Uro2. $\mathrm { U } _ { \mathrm { r } { 0 } 2 }$

## 12.4.2.5 Test Result

## PASS

The test passes if and only if all measured values satisfy  I Uro1 - Uro2 I \~ 100 m V ( rms) $\left| U _ { \mathrm { r o 1 } } - U _ { \mathrm { r o 2 } } \right| \leq 1 0 0 \mathrm { m V } ( \mathrm { r m s } )$

## FAIL

The test fails if all measured values satisfy  I Urol - Ur0 2 I > 100 m V ( rms) $\bigg | U _ { \mathrm { r o 1 } } - U _ { \mathrm { r o 2 } } \bigg | > 1 0 0 \mathrm { m V ( r m s ) }$

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.3 MPP.PTX.CPX.POW.XCE\_HANDLING.TC3

## 12.4.3.1 Purpose

The purpose of this test is to verify that a PTxDUT does not adjust the power level after the interval txce\_responsetimeout + tdelay + tactive from the end of the ASK XCE packet. $+ \mathrm { \ t _ { a c t i v e } }$

## 12.4.3.2 Applicability

All MPP Power Transmitter products.

## 12.4.3.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=5 W  
l Let the TPR regulate the power level to its target operating point.  
l Set the Control Error Value to −60 in five XCE data packets.  
l Enable the TPR to reach its target operating voltage before sending a XCE=−60 data packet

## Measurements:

l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.3.4 Test Procedure

1. Let the system proceed to the power transfer phase.  
2. Disable the ILIM loop to prevent ILIM from reducing once is away from its target value.  
3. After the target load is reached, measure $\mathrm { U } _ { \mathrm { r } { 0 } 3 }$ at $( 4 7 . 5 \pm 0 . 5 )$ ms from the end of each ASK $\mathrm { { X C E } } = - 6 0$ .  
4. NOTE: Make sure to ignore the spurious transition in the communications signal following XCE data packet with respect to the timing of $\mathrm { U } _ { \mathrm { r } { 0 } 3 }$ .  
5. Measure $\mathrm { U } _ { \mathrm { r } 0 4 }$ at $\left( 1 6 \pm \ : 1 \right)$ ms before the starts of the data packets directly following the data packets used in step 2.

## 12.4.3.5 Test Result

## PASS

The test passes if and only if all measured values satisfy  luro3 - Uro41:::; 100 mV(rms) $\left| U _ { \mathrm { r o 3 } } - U _ { \mathrm { r o 4 } } \right| \leq 1 0 0 \mathrm { m V ( r m s ) }$

## FAIL

The test fails if all measured values satisfy  luro3 - Uro41 > 100 mV(rms) $\bigg | U _ { \mathrm { r o 3 } } - U _ { \mathrm { r o 4 } } \bigg | > 1 0 0 \mathrm { m V ( r m s ) }$

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.4 MPP.PTX.CPX.POW.XCE\_HANDLING.TC4

## 12.4.4.1 Purpose

The purpose of this test is to verify that a PTxDUT waits until $\mathfrak { t } _ { \mathrm { x c e . } }$ \_responsetimeout + $\mathrm { t _ { d e l a y } }$ from the end of the ASK XCE before adjusting the power level.

## 12.4.4.2 Applicability

All MPP Power Transmitter products.

## 12.4.4.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load = 5 W  
l Let the TPR regulate the power level to its target operating point.  
l Set the Control Error Value to −60 in five XCE data packets.  
l Enable the TPR to reach its target operating voltage before sending a XCE =−60 data packet

## Measurements:

l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

## Position (state spacing) Requirement

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.4.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Set the TPR to send SRQ/pch with a value of 100 ms upon entering negotiation phase. The PTxDUT is expected to respond with ACK.  
3. Let the system proceed to the power transfer phase.  
4. After the target load is reached, measure $\mathrm { U } _ { \mathrm { r } { 0 } 1 }$ at (16 ±1) ms before the start of each XCE = −60 data packet.  
5. Measure $\mathrm { U } _ { \mathrm { r } { 0 } 2 }$ at $( 2 1 + 1 0 0 ) = 1 2 1$ ms from the end of the ASK XCE = −60 data packet.

NOTE: Make sure to ignore the spurious transition in the communications signal following the XCE data packets with respect to the timing of $\mathrm { U } _ { \mathrm { r } { 0 } 2 }$ .

## 12.4.4.5 Test Result

## PASS

The test passes if and only if all measured values satisfy  I Uro1 - Uro2 I :S 100 m V ( rms) $\left| U _ { \mathrm { r o 1 } } - U _ { \mathrm { r o 2 } } \right| \leq 1 0 0 \mathrm { m V ( r m s ) }$

## FAIL

The test fails if all measured values satisfy  I Urol - Uro2 I > 100 m V ( rms) $\bigg | U _ { \mathrm { r o 1 } } - U _ { \mathrm { r o 2 } } \bigg | > 1 0 0 \mathrm { m V ( r m s ) }$

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.5 MPP.PTX.CPX.POW.XCE\_TIMEOUT

## 12.4.5.1 Purpose

The purpose of this test is to verify that the PTxDUT disables power transfer after XCE packet $\mathrm { t _ { x c e . } }$ \_imeout.

## 12.4.5.2 Applicability

All MPP Power Transmitter products.

## 12.4.5.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=5W  
l Others at default.

## Measurements:

l Output of FSK demodulator  
l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l Time interval txce\_timeout $\mathfrak { t } _ { \mathrm { x c e . } }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.5.4 Test Procedure

1. Let the system proceed to the power transfer phase.  
2. After the target load is reached, set the TPR XCE packet interval to 2150ms.  
3. The PTxDUT is expected to remove power after exceeding timeout.

## 12.4.5.5 Test Result

## PASS:

The test passes if and only if the PTxDUT removes Power transfer as indicated by $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ dropping below the 200 mV (pkpk) level after a duration exceeding txce\_timeout. $\mathrm { t _ { x c e . } }$

$$
2 0 0 0 \mathrm{ms} \leq t _ {\text { xce\_timeout}} \leq 2 1 0 0 \mathrm{ms}
$$

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.6 MPP.PTX.CPX.POW.PLA\_HANDLING.TC1

## 12.4.6.1 Purpose

The purpose of this test is to verify that a PTxDUT waits until tplaresponsetimout + tpla\_delay from the end of the PLA data packet before adjusting the power level.

## 12.4.6.2 Applicability

All MPP Power Transmitter products.

## 12.4.6.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=10 W  
l Let the TPR regulate the power level to its target operating point.  
l After power transfer has stabilised at target load, set TPR to report $\mathrm { P _ { P R , e s t } } = \mathrm { P _ { P R } } \cdot 6 6 9$ mW  
l Enable the TPR to reach its target operating voltage before sending a PLA data packet

## Measurements:

l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.6.4 Test Procedure

1. Set the TPR to target 10 W load.  
2. Place the TPR on the PTxDUT, and let the system proceed to the power transfer phase and reach the target load.  
3. Measure $\mathrm { U } _ { \mathrm { r } { 0 } 1 }$ in the window before the start of each PLA data packet that is set to report $\mathrm { P _ { P R , e s t } } = \mathrm { P _ { P R } } \cdot 6 6 9$ mW.  
NOTE: PTx is expected to NAK the PLA data packets mentioned above.  
4. Measure $\mathrm { U } _ { \mathrm { r o } 2 } \mathrm { a t } \mathrm { t } _ { \mathrm { p } }$ laresponsetimout $\mathbf { + \Delta t _ { p l a \_ d e l a y } }$ from the end of the PLA data packets in step 3.

## 12.4.6.5 Test Result

## PASS

The test passes if and only if measured value satisfies $\Big | U _ { \mathrm { r o 1 } } - U _ { \mathrm { r o 2 } } \Big | \leq 1 0 0 \mathrm { m V } ( \mathrm { r m s } )$

## FAIL

The test fails if measured value satisfies $\bigg | U _ { \mathrm { r o 1 } } - U _ { \mathrm { r o 2 } } \bigg | > 1 0 0 \mathrm { m V ( r m s ) }$

## Inconclusive:

l Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.  
l The PTxDUT removed the power signal before measurements can be taken.  
l If the PTxDUT does not respond with NAK to the PLA data packets.

## 12.4.7 MPP.PTX.CPX.POW.PLA\_HANDLING.TC2

## 12.4.7.1 Purpose

The purpose of this test is to verify that a PTxDUT does not adjust the power level after the $\mathrm { \Delta t _ { n l a \ a c t i v e } }$ interval.

![](images/d743c80ef671ee2aecbaeaae9b6d7b1ad0d7336d7a42d364a20019548d377d64.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["PLA"] --> B["Pattern"]
  B --> C["t_pla_active"]
  C --> D["U_ro3"]
  D --> E["U_ro4"]
  E --> F["ASK Packet"]
    style A fill:#000,stroke:#fff,color:#fff
    style F fill:#000,stroke:#fff,color:#fff
    subgraph Pattern["\"Pattern\""]
        B
        C
        D
        E
    end
    style B stroke:#000,stroke-width:2px
    style C stroke:#000,stroke-width:2px
    style D stroke:#000,stroke-width:2px
    style E stroke:#000,stroke-width:2px
    note1["t_plaactive"]
    note2["t_pla_delay"]
    note3["t_pla responsible timeout"]
    note4["t_pla_active"]
```
</details>

## 12.4.7.2 Applicability

All MPP Power Transmitter products.

## 12.4.7.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=10 W.  
l Let the TPR regulate the power level to its target operating point.  
l After power transfer has stabilised at target load, set TPR to report $\mathrm { P _ { P R , e s t } = P _ { P R } - 6 6 9 ~ m W } .$  
l Enable the TPR to reach its target operating voltage before sending a PLA data packet.

## Measurements:

l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.7.4 Test Procedure

Continued from MPP.PTX.CPX.POW.PLA\_HANDLING.TC1

1. Measure $\mathrm { U } _ { \mathrm { r } { 0 } 3 }$ tplaresponsetimeout $+ \mathrm { t _ { p l a \_ d e l a y } + \mathrm { t _ { p l a \_ a c t i v e } \ f r o m } }$ the $\mathrm { P L A }$ data packet that is set to report $\mathrm { \Delta \stackrel { \circ } { P } _ { P R , e s t } = P _ { P R } - 6 6 9 ~ m W }$ .

NOTE: Make sure to ignore the spurious transition in the communications signal following PLA data packet with respect to the timing of Uro3. $\mathrm { U } _ { \mathrm { r } { 0 } 3 } .$

2. Measure $\mathrm { U } _ { \mathrm { r } 0 4 }$ at 16 ms ±1 ms before the start of the data packet directly following the PLA data packet that is set to report $\mathrm { P _ { P R , e s t } } = \mathrm { P _ { P R } } \cdot 6 6 9$ mW.

## 12.4.7.5 Test Result

## PASS

The test passes if and only if measured value satisfies $\bigg | U _ { \mathrm { r o 3 } } - U _ { \mathrm { r o 4 } } \bigg | \leq 1 0 0 \mathrm { m V ( r m s ) }$

## FAIL

The test fails if measured value satisfies $\bigg | U _ { \mathrm { r o 3 } } - U _ { \mathrm { r o 4 } } \bigg | > 1 0 0 \mathrm { m V ( r m s ) }$

## Inconclusive:

l Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.  
l The PTxDUT removed the power signal before measurements can be taken.

## 12.4.8 MPP.PTX.CPX.POW.PLA\_TIMEOUT

## 12.4.8.1 Purpose

The purpose of this test is to verify that the PTxDUT disables power transfer at $\mathrm { \Delta t _ { p l a } }$ \_timeout.

## 12.4.8.2 Applicability

All MPP Power Transmitter products.

## 12.4.8.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

l Target load=5W  
l Others at default.

Measurements:

l Output of FSK demodulator  
l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.8.4 Test Procedure

1. Let the system proceed to the power transfer phase.  
2. After the target load is reached, set the TPR such that the PLA interval is set to 8450 ms.  
3. Let the test run until the next PLA data packet is sent or the PTxDUT removes power signal.

## 12.4.8.5 Test Result

## PASS:

The test passes if and only if the PTxDUT has removed the power signal as indicated by $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ dropping below the 200 mV (pk-pk) level within 7600 ms $\leq \mathrm { t _ { p l a \_ t i m e o u t } } \leq 8 4 0 0$ ms

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.9 MPP.PTX.CPX.POW.RESTRICTED\_MODE\_ONLY

## 12.4.9.1 Purpose

The purpose of this test is to verify that the PTxDUT does not advertise MPP pattern when PCH is less than 20 ms.

## 12.4.9.2 Applicability

All MPP Power Transmitter products

## 12.4.9.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=5W  
l Others at default.

## Measurements:

l Output of FSK demodulator  
l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l Operating frequency $\mathrm { f _ { o p } }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.9.4 Test Procedure

1. Let the TPR respond to digital pings.  
2. At Digital Ping 128 kHz, set the TPR to request MPP restricted mode by sending XID Restricted bit set to "1".  
3. The PTxDUT is expected to remove the power signal and reping at 360 kHz.  
4. At Digital Ping 360 kHz, set the TPR to request MPP restricted mode by sending XID Restricted bit set to $" 1 "$ and send PCH = 15 ms.  
5. Set the TPR to send CFG packet.  
6. Let the system proceed to the power transfer phase at 360 kHz.  
7. After the target load is reached, wait until control stabilises, then measure $\mathrm { f _ { o p } } .$

## 12.4.9.5 Test Result

## PASS:

The test passes if and only if the following are met:

The PTxDUT proceeds to the power transfer phase at $f _ { \mathrm { o p } }$ in the range 359.46 kHz to 360.54 kHz.

## AND

that the PTxDUT does not advertise MPP pattern after CE packets.

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.10 MPP.PTX.CPX.POW.RESTRICTED\_TO\_FULL\_POWERON

## 12.4.10.1 Purpose

The purpose of this test is to verify that the PTxDUT allows transition from MPP Restricted Mode to MPP Full Mode without power transfer interruption.

## 12.4.10.2 Applicability

All MPP Power Transmitter products

## 12.4.10.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=5W  
l Others at default.

## Measurements:

l Output of FSK demodulator  
l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l Time interval tresponse

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.10.4 Test Procedure

1. Let the TPR respond to digital pings.  
2. At Digital Ping 128 kHz, set the TPR to request MPP restricted mode by sending XID Restricted bit set to "1".  
3. The PTxDUT is expected to remove power signal and reping at 360 kHz.  
4. At Digital Ping 360 kHz, set the TPR to request MPP restricted mode by sending XID Restricted bit set to $" 1 "$ and send $\mathrm { P C H } = 2 0 ~ \mathrm { m } s $ .  
5. Let the system proceed to the power transfer phase.  
6. The PTxDUT is expected to send MPP pattern within $\mathrm { t _ { r e s p o n s e } }$ after every CE packet.  
7. After the target load is reached, wait until control stabilises.  
8. Set the TPR to request renegotiation to MPP Full mode by sending NEGO after the MPP pattern.  
9. The PTxDUT is expected to ACK the NEGO.  
10. Set the TPR to send ECAP, GET[ECAP], GET[PLAP], PLAP, and SRQ/pch with a value of 5 ms,  
11. The PTxDUT is expected to ACK TPR's ECAP, TPR's PLAP, and SRQ/pch, and send corresponding reply to TPR's GET[ECAP] & GET[PLAP].  
12. Let system proceed to MPP Full Mode power transfer without removing the power signal.  
13. Measure Uro. Uro expected to remain above 7 V (pk-pk).

## 12.4.10.5 Test Result

## PASS:

The test passes if the PTxDUT was able to support TPR's NEGO to transition from Restricted to MPP Full Mode without removing Power as indicated by presence of FSK comms

## AND

$\mathrm { { U } } _ { \mathrm { { r } } 0 }$ does not go below 7 V (pk-pk).

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.11 MPP.PTX.CPX.POW.TNEGTRANSITION\_TIMEOUT

## 12.4.11.1 Purpose

The purpose of this test is to verify that the PTxDUT removes the power signal if the PRx fails to complete the negotiation after the transition within tnegtransitiontimeout.

## 12.4.11.2 Applicability

All MPP Power Transmitter products.

## 12.4.11.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=5W  
l Others at default.

## Measurements:

l Output of FSK demodulator  
l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l Time interval tterminate, tnegtransitiontimeout

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.11.4 Test Procedure

1. Let the TPR respond to digital pings.  
2. At Digital Ping 128 kHz, set the TPR to request  MPP restricted mode by sending XID Restricted bit set to "1".  
3. The PTxDUT is expected to remove power signal and reping at 360 kHz.  
4. At Digital Ping 360 kHz, set the TPR to request  MPP restricted mode by sending XID Restricted bit set to "1" and send PCH = 20ms.  
5. Let the system proceed to the power transfer phase.  
6. The PTxDUT is expected to send MPP pattern after every CE packet.  
7. After the target load is reached, wait until control stabilises.  
8. Set the TPR to request renegotiation to MPP-full mode by sending NEGO after the MPP pattern.  
9. The PTxDUT is expected to ACK the NEGO.  
10. Set the TPR to send ECAP and then send GET[ECAP] and GET[PLAP].  
11. The PTxDUT is expected to ACK TPR's ECAP, TPR's PLAP and send corresponding reply to TPR's GET[ECAP] & GET[PLAP].  
12. Repeat steps 10 to 11 until the PTxDUT removes the power signal.  
13. The PTxDUT is expected to remove the power signal after tnegtransitiontimeout + tterminate after NEGO packet.

## 12.4.11.5 Tests Result

## PASS:

The test passes if the PTxDUT removes the power signal within 1800 ms ≤ ( tnegtransitiontimeout + tterminate ) ≤ (2000ms + tterminate\_max) when the TPR fails to complete the negotiation.

NOTE: t terminate ≤ 28 ms

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.12 MPP.PTX.CPX.POW.RESTRICTED\_TO\_FULL\_POWEROFF

## 12.4.12.1 Purpose

The purpose of this test is to verify that the Power Transmitter product allows transition from MPP Restricted Mode to MPP Full Mode with power transfer interruption.

## 12.4.12.2 Applicability

All MPP Power Transmitter products

## 12.4.12.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=5W  
l Others at default.

## Measurements:

l Output of FSK demodulator  
l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l Time interval tterminate

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.12.4 Test Procedure

1. Let the TPR respond to digital pings.  
2. At Digital Ping 128 kHz, set the TPR to request MPP restricted mode by sending XID Restricted bit set to "1".  
3. Set the TPR to send SRQ/freqsel=360 kHz during negotiation, the PTxDUT is expected to ACK this, remove power signal and reping at 360 kHz.  
4. At Digital Ping 360 kHz, set TPR to request MPP restricted mode by sending XID Restricted bit set to $" 1 "$ and send PCH = 20 ms.  
5. Let the system proceed to the power transfer phase.  
6. The PTxDUT is expected to send MPP pattern after every CE packet.  
7. After the target load is reached, wait until control stabilises.  
8. Set the TPR to send EPT/RST.  
9. The PTxDUT is expected to remove power signal within $\mathsf { t } _ { \mathrm { t e r m i n a t e } }$ after EPT/RST and restart Ping phase.  
10. Measure the time interval $\mathtt { t _ { t e r m i n a t e } }$ from the end EPT/RST packet until the $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ drops below the 200mV(pk-pk).

## 12.4.12.5 Test Result

## PASS:

The test passes if the PTxDUT was able to support TPR's transition from MPP Restricted Mode to MPP Full Mode by removing power in $\mathrm { t _ { t e r m i n a t e } } \leq 2 8$ ms after EPT/RST then proceeding to ping phase.

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.13 MPP.PTX.CPX.POW.ADVERTISE\_MPP\_SUPPORT

## 12.4.13.1 Purpose

The purpose of this test is to verify that the PTxDUT continuously advertises MPP capabilities using the MPP Pattern after each CE packets during the Power Control Hold-Off Time $\mathrm { \Delta t _ { d e l a y } }$ window.

## 12.4.13.2 Applicability

All MPP Power Transmitter products

## 12.4.13.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=5W  
l Others at default.

## Measurements:

l Output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.13.4 Test Procedure

1. Let the TPR respond to digital pings.  
2. At Digital Ping 128 kHz, set the TPR to request MPP restricted mode by sending XID Restricted bit set to "1".  
3. The PTxDUT is expected to remove power signal and reping at 360 kHz.  
4. At Digital Ping 360 kHz, set the TPR to request MPP restricted mode by sending XID Restricted bit set to "1" and send $\mathrm { P C H } = 2 0 \mathrm { m } s$ .  
5. Let the system proceed to the restricted MPP power transfer phase at 360 kHz.  
6. The PTxDUT is expected to send MPP pattern after every CE packet.  
7. After the target load is reached, wait until control stabilises.  
8. Check the TPR communication logs and important time parameters.

## 12.4.13.5 Test Result

## PASS:

The test passes if the PTxDUT continuously advertises FSK MPP Pattern after CE packets.

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.14 MPP.PTX.CPX.POW.ILLEGAL\_PACKET.001

## 12.4.14.1 Purpose

The Purpose of this test is to verify that the PTxDUT removes the power signal after receiving an illegal data packet.

## 12.4.14.2 Applicability

All MPP Transmitter products

## 12.4.14.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=5W  
l Others at default.

## Measurements:

l Output of FSK demodulator  
l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l Time interval tterminate

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.14.4 Test Procedure

1. Let the system proceed to the MPP Full Mode power transfer phase.  
2. Set the TPR such that it will send the illegal packet: CE packet every (5 ± 3) seconds after the first XCE data packet.  
3. The PTxDUT is expected to remove power $\mathsf { t } _ { \mathrm { t e r m i n a t e } }$ after receiving illegal packet.

## 12.4.14.5 Test Result

## PASS:

The test passes if and only if the PTxDUT has removed the power signal in $\mathrm { t _ { t e r m i n a t e } } \leq 2 8$ ms after receiving illegal data packet.

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.14.6 Additional Test

Apart from the differences in the illegal data packets used, the test listed in the table below are identical to the test MPP.PTX.CPX.POW.ILLEGAL\_PACKET.001.

<table><tr><td>Test Name</td><td>Illegal Packet</td></tr><tr><td>MPP.PTX.CPX.POW.ILLEGAL_PACKET.002</td><td>RP</td></tr><tr><td>MPP.PTX.CPX.POW.ILLEGAL_PACKET.003</td><td>RP8</td></tr><tr><td>MPP.PTX.CPX.POW.ILLEGAL_PACKET.004</td><td>SIG</td></tr><tr><td>MPP.PTX.CPX.POW.ILLEGAL_PACKET.005</td><td>ID</td></tr><tr><td>MPP.PTX.CPX.POW.ILLEGAL_PACKET.006</td><td>XID</td></tr><tr><td>MPP.PTX.CPX.POW.ILLEGAL_PACKET.007</td><td>PCH</td></tr><tr><td>MPP.PTX.CPX.POW.ILLEGAL_PACKET.008</td><td>CFG</td></tr></table>

## 12.4.15 MPP.PTX.CPX.POW.RENEGOTIATION

## 12.4.15.1 Purpose

The purpose of this test is to verify that the PTxDUT implements correct the timing during renegotiation.

## 12.4.15.2 Applicability

All MPP Power Transmitter Products

## 12.4.15.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=5W  
l Others at default.

## Measurements:

l Output of FSK demodulator  
l Non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l Time intervals trenegotiate + tterminate

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.15.4 Test Procedure

1. Let the system proceed to the power transfer phase.  
2. After the target load is reached, let the test run and wait until control stabilises.  
3. Set the TPR to request renegotiation by sending NEGO packet.  
4. The PTxDUT is expected to ACK this.  
5. Mute the TPR after step 4.  
6. The PTxDUT is expected to remove the power signal.  
7. Save the TPR logs and measure time(trenegotiate + tterminate) it took to remove the power signal.

## 12.4.15.5 Test Result

## PASS:

The test passes if and only if the PTxDUT has remove power signal between 700 ms $( \mathrm { t _ { r e n e g o t i a t e \_ m i n } } )$ and 928 ms (trenegotiate\_max+tterminate) after the PTxDUT ACK and before muting the TPR.

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.16 MPP.PTX.CPX.POW.ECAP\_UPDATE

## 12.4.16.1 Purpose

The purpose of this test is to verify that the PTxDUT, after completing the power throttling and reaching a safe power level, respond with ATN and report the updated negotiable power levels (using PTx ECAP data packet) to PRx within tcapupdate.

![](images/9b91937098fdebe456c02c88547bd84a0503233d4df1761c07246acddf6eecd5.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["PLA"] --> B["NAK"]
  B --> C["PLA"]
  C --> D["ATN"]
  D --> E["DSR/POLL"]
  E --> F["ECAP"]
  G["tcapupdate"] --> D
```
</details>

## 12.4.16.2 Applicability

All MPP Power Transmitter Products

## 12.4.16.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=10 W  
l Let the TPR regulate the power level to its target operating point.  
l After power transfer has stabilised at target load, set TPR to report $\mathrm { P _ { P R , e s t } = P _ { P R } - 6 6 9 m W }$ Enable the TPR to reach its target operating voltage before sending a PLA data packet

## Measurements:

l  Time interval tcapupdate

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

## 12.4.16.4 Test Procedure

1. Set TPR to target 10W load.  
2. Mate the PTxDUT and the TPR, and let the system proceed to the power transfer phase.  
3. After the target load is reached, set the TPR to report $\mathrm { P _ { P R , e s t } } = \mathrm { P _ { P R } } \cdot 6 6 9$ mW and $\mathrm { P _ { R E C T } , e s t } = \mathrm { P _ { R E C T } } - 6 6 9$ mW.  
4. The TPR shall keep sending $\mathrm { P _ { P R , e s t } } = \mathrm { P _ { P R } } - 6 6 9$ mW and $\mathrm { P _ { R E C T , e s t } } = \mathrm { P _ { R E C T } } - 6 6 9$ mW until $\mathrm { P _ { r e c t } }$ is reduced below 5 W.  
NOTE: The PTxDUT is expected to NAK the PLA mentioned above.  
5. Set the TPR to continue sending PLA without the 669mW offset.  
6. The PTxDUT is expected to respond ATN to PLA after completing the power throttling and reaching a safe power level.  
7. Set the TPR to respond DSR/POLL to ATN.  
8. The PTxDUT is expected to send its updated ECAP.  
9. Measure tcapupdate.

## 12.4.16.5 Test Results

## PASS:

The test passes if and only if the PTxDUT responds ATN to PLA after completing the power throttling and starts sending its ECAP within $\mathrm { t _ { c a p u p d a t e } } \leq 1 0 0 0 \mathrm { m s }$ .

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.4.17 MPP.PTX.CPX.POW.Calibration.TC1

## 12.4.17.1 Purpose

This test verifies that the PTxDUT implements the transitions described in the Delta Ploss state diagram (See MPP Communications Protocol book).

The test checks that calibration succeeds with a Calibration procedure consisting of:

l CAL\_ENTER[Resume=ZERO]  
l CAL\_OP[INIT]  
l CAL\_CAPTURE for 20 points at each of 4 power load levels  
l CAL\_OP[COMMIT]  
l CAL\_EXIT[Clear=ZERO]

## 12.4.17.2 Applicability

MPP25 PTx products

## 12.4.17.3 Setup

## 12.4.17.3.1 Test Tools

TPR#MPP4

## 12.4.17.3.2 Measurements

Output of FSK demodulator

## 12.4.17.3.3 Differences from the default configuration

Use the DPLC 3 calibration configuration.

## 12.4.17.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.17.4 Test procedure

1. Power on the PTxDUT with the surface clear.  
2. Mate the PTxDUT to the TPR.  
3. Let the TPR proceed to Power transfer phase.  
4. Let the TPR begin Delta Ploss Calibration.  
5. Let the TPR ramp up its load to the maximum negotiable power  
6. Wait until control stabilises

## 12.4.17.5 Test results

## 12.4.17.5.1 Pass

The test passes if and only if the following are met:

l In response to CAL\_CAPTURE from the TPR for each Calibration power level, the PTxDUT sends CAL\_CAPTURE\_RSP[ Status = 0 (ACEPTED) ]  
l In response to CAL\_OP[ COMMIT ] from the TPR, the PTxDUT sends CAL\_OP\_RSP[ Status = 0 (ACCEPTED) ].  
l At any time the PTxDUT sends CAL\_ENTER\_RSP:  
l CAL\_ENTER\_RSP[ Parameter A ≥ 80 ]  
l CAL\_ENTER\_RSP[ Parameter B = 10 ]  
l In response to CAL\_ENTER[ Resume = ZERO ] from the TPR, the PTxDUT sends CAL\_ENTER\_RSP[ Response = ONE (ACCEPTED) ].

## 12.4.18 MPP.PTX.CPX.POW.Calibration.TC3

## 12.4.18.1 Purpose

The test verifies that the PTxDUT executes the protocol for Delta Ploss Calibration flow under these scenarios:

l Two Calibration flows consisting of

l 3 levels of 20 points each in MODE1

NOTE: MODE1 = The power mode with the second highest value of Potential Load Power reported in MODEXCAP

l 1 level of 20 points each in MODE2 with extending calibration

NOTE: MODE2 = The power mode with the highest value of Potential Load Power reported in MODEXCAP

## 12.4.18.2 Applicability

MPP25 PTx products

## 12.4.18.3 Setup

## 12.4.18.3.1 Test Tools

TPR#MPP4

## 12.4.18.3.2 Measurements

Output of the FSK demodulator

## 12.4.18.3.3 Differences from the default configuration

Use the DPLC4 calibration configuration without the 4th power level.

## 12.4.18.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.18.4 Test Procedure

1. Power on the PTxDUT with its surface clear  
2. Mate the PTxDUT with the TPR  
3. Let the TPR proceed to 360 kHz Negotiation phase  
4. The test ends if the PTxDUT reports MODECAP[ CPM support = ONE ]  
5. If the PTxDUT supports more than one power mode, then assign MODE1 and MODE2 from the MODEXCAP data packet.  
6. Let the TPR proceed to the power transfer phase.  
7. Let the TPR send MSR[Session Preference = 1, Main Mode = MODE1]  
8. Perform Delta Ploss calibration  
9. Let the TPR ramp up power to the guaranteed load power  
10. Wait until control stabilises.  
11. Let the TPR send MSR[Session Preference = 1, Main Mode = MODE2]  
12. Wait for the PTxDUT to send MSS[Status=SUCCESS, Error Code=NO\_ERR]  
NOTE: The PTxDUT may send the MSS data packet either without power interruption, after going through a cloak phase, or after a restart.  
13. Let the TPR initiate DPLC4 starting at the 4th power level.  
14. The test ends when the TPR sends CAL\_EXIT.

## 12.4.18.5 Test results

## 12.4.18.5.1 Pass

The test passes if and only if criteria (A) or criteria (B) are met:

l Criteria (A)  
l In step 4, the PTxDUT reports MODECAP[ CPM support = ONE ]

## OR

l Criteria (B)  
l In response to CAL\_CAPTURE from the TPR for each Calibration power level, the PTxDUT sends CAL\_CAPTURE\_RSP[ Status = 0 (ACCEPTED) ]  
l In response to CAL\_OP[ COMMIT ] from the TPR, the PTxDUT sends CAL\_OP\_RSP[ Status = 0 (ACCEPTED) ].  
l At any time the PTxDUT sends CAL\_ENTER\_RSP:  
l CAL\_ENTER\_RSP[ Parameter A ≥ 80 ]  
l CAL\_ENTER\_RSP[ Parameter B = 10 ]  
l In response to CAL\_ENTER[ Resume = ONE ] from the TPR, the PTxDUT sends CAL\_ENTER\_RSP[ Response = ONE (ACCEPTED) ].

## 12.4.19 MPP.PTX.CPX.POW.MAX\_NEGOTIABLE\_POWER

## 12.4.19.1 Purpose

The purpose of this test is to verify that an MPP15 PTx product limits the maximum negotiable power to 15 W even if successful Delta Ploss calibration is completed.

This test is to verify the requirements mentioned in the MPP System Specification, PTx Delta-PLoss Spec 1.

## 12.4.19.2 Applicability

MPP15 PTx products

## 12.4.19.3 Setup

## 12.4.19.3.1 Test Tools

TPR#MPP4

## 12.4.19.3.2 Measurements

Output of FSK demodulator

## 12.4.19.3.3 Differences from the default configuration

None

## 12.4.19.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.4.19.4 Test procedure

1. Power on the PTxDUT with its surface clear.  
2. Mate the PTxDUT and the TPR, and proceed to the power transfer phase.  
3. If the ECAP[CAL=0] end the test here.  
4. Complete Delta Ploss calibration.  
5. Let the TPR ramp up its load to the new negotiable load power.  
6. Wait until control stabilises.  
7. Let the TPR request GET[PTx Extended Capabilities]. Save the negotiable load power as P1 and potential load power as P2.

## 12.4.19.5 Test results

## 12.4.19.5.1 Pass

The test passes either of the following are met:

l ECAP[Potential Load Power=15 W, CAL=0]

OR

l CAL\_OP\_RSP[Status = ACCEPTED (0)]

l $\mathrm { P } 1 \leq 1 5 \mathrm { ~ W ~ }$

l $\mathrm { P } 2 = 1 5 \mathrm { ~ W ~ }$

## 12.5 Cloak Phase Tests

## 12.5.1 MPP.PTX.CPX.CLOAK.ENTER\_CLOAK.TC1

## 12.5.1.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product correctly enters cloak.

![](images/7a09e46344a9df8635df13960434a25f8bade18a36c44972d27a3ac54d762c56.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["CLOAK"] --> B["ACK"]
  B --> C["tcloak"]
  C --> D["CLOAK"] --> E["ACK"]
  E --> F["tcloak"]
  F --> G["Cloak exit sequence"]
  G --> H["XCE"]
    style A fill:#f9f,stroke:#333
    style H fill:#bbf,stroke:#333
    note right of G
        PRx decides to exit cloak
    end
```
</details>

## 12.5.1.2 Applicability

All MPP Power Transmitter products.

## 12.5.1.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

target load=5W

others at default.

## Measurements:

l output of FSK demodulator  
l rectifier voltage  
l the time intervals tterminate, tcloak $\mathrm { t _ { t e r m i n a t e } , t _ { c l o a k } }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.5.1.4 Test Procedure

1. Set TPR to negotiate cloak delay value= 500 ms using SRQ/cloakl.  
2. Mate the PTxDUT and the TPR, and measure the ping level at which the connection is established during Ping Phase.  
3. Take the following measurements 10 ms ±1 ms, before TPR sends the first data packet in Digital Ping at 360 kHz:  
l Rectifier voltage, call it DPL  
4. Let the system proceed to the power transfer phase.  
5. Once in the power transfer phase, set the TPR to go to Cloak phase by sending an ASK CLOAK packet with Cloak:Generic reason.  
6. Set the TPR to always respond CLOAK-F to FSK-ATN.  
7. Let the PTxDUT respond to the ASK CLOAK packet sent by the TPR.  
8. Let the system go to Cloak phase and remain there for at least 5x $\mathtt { t _ { c l o a k } }$ Cloak Ping cycles.  
9. Measure all the ping level during Cloak Ping.  
10. Take the following measurements 10 ms ±1 ms, before the TPR sends the first data packet in each Cloak Ping:  
l Rectifier voltage, call it CPLs  
11. Check time parameters $( \mathrm { t } _ { \mathrm { t e r m i n a t e } } ,$ and $\mathrm { t } _ { \mathrm { c l o a k } } )$ as per diagram below.

NOTE: When measuring time intervals, follow the illustration below.

A. PTx removes power signal after TPR CLOAK packet.

![](images/520383d4eb0de8154a082c974c41a79db7fe054fe378a774e2432e5e03d9ee8d.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["ASK-CLOAK"] --> B["ACK"]
  B --> C["t_cloak"]
  C --> D["ASK-CLOAK"]
  D --> E["t_terminate"]
```
</details>

B. PTx responds with FSK-ATN to TPR CLOAK packet.

![](images/2a713805b82b8ae44ad1fcec26c4a30e94b6377531ce4b23ee083dd3a0025505.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["ASK-CLOAK"] --> B["ATN"]
  B --> C["ASK-CLOAK/F"]
  C --> D["ACK"]
  D --> E["t_cloak"]
  D --> F["t_terminate"]
  F --> G["ASK-CLOAK"]
```
</details>

## 12.5.1.5 Test Result

## PASS:

The test passes if the PTxDUT terminates Power Transfer within $\mathrm { t _ { t e r m i n a t e } } \leq 2 8$ ms after responding with FSK ACK to TPR's ASK CLOAK Packet and that Power transfer resumes after time interval of $\mathrm { t } _ { \mathrm { c l o a k } } = 5 0 0$ ms ±25 ms, measured from the end of ACK to start of the next CLOAK ping, for all $\mathrm { t _ { c l o a k } }$ Cloak Ping cycles.

after responding with FSK ACK to TPR ASK Cloak

## AND

all measured $\mathrm { C P L } s = \mathrm { D P L } \pm 5 \%$

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.5.1.6 Additional Test

Apart from the CLOAK reason, the tests listed below are identical to MPP.PTX.CPX.CLOAK.ENTER\_CLOAK.TC1.

<table><tr><td>Test Name</td><td>CLOAK Reason</td></tr><tr><td>MPP.PTX.CPX.CLOAK.ENTER_CLOAK.TC2</td><td>2: Thermally constrained</td></tr><tr><td>MPP.PTX.CPX.CLOAK.ENTER_CLOAK.TC3</td><td>3: Insufficient Power</td></tr><tr><td>MPP.PTX.CPX.CLOAK.ENTER_CLOAK.TC4</td><td>4: Coex Mitigation</td></tr><tr><td>MPP.PTX.CPX.CLOAK.ENTER_CLOAK.TC5</td><td>5: End of Charge</td></tr></table>

## 12.5.2 MPP.PTX.CPX.CLOAK.EXIT\_CLOAK\_NATURAL

## 12.5.2.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product correctly exits cloak.

## 12.5.2.2 Applicability

All MPP Power Transmitter products.

## 12.5.2.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=15W

Other settings default.

## Measurements:

l output of FSK demodulator  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.5.2.4 Test Procedure

1. Let the system proceed to the power transfer phase.  
2. Once in the Power Transfer Phase, set the TPR to initiate Cloak with reason: insufficient Power.  
3. If the PTxDUT responds with ATN, set TPR to deny comms and send Cloak:Forced.  
4. Let the system go to Cloak phase.  
5. Let the system stay for 5x Cloak $\mathrm { P i n g - t _ { c l o a k } }$ cycle.  
6. Set the TPR to initiate cloak exit by sending REPORT[PRx ID] to PTx. PTx is expected to ACK this.  
7. Set the TPR to send GET[PTx XID]. PTx is expected to send its XID.  
8. System is expected to exit cloak phase and go to Power transfer phase.  
9. Set the TPR to send XCE packet, PTx is expected to keep the power signal ON.

## 12.5.2.5 Test Result

## PASS:

The test passes if the PTxDUT ACK's the REPORT[PRx ID], replies with its ID to GET[PTx XID], and keeps the power signal.

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.5.3 MPP.PTX.CPX.CLOAK.EXIT\_CLOAK\_ILL\_PACKET.001

## 12.5.3.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product exits cloak after receiving illegal data packet.

## 12.5.3.2 Applicability

All MPP Power Transmitter products.

## 12.5.3.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

## Measurements:

l output of FSK demodulator  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l time interval: tterminate  
l Operating Frequency $\mathbf { f } _ { \mathrm { o p } }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.5.3.4 Test Procedure

1. Let the system proceed to the power transfer phase.  
2. Once in the Power Transfer Phase, set the TPR to initiate Cloak with reason: Generic reason.  
3. If the PTxDUT responds with ATN, set TPR to deny comms and send Cloak:Forced.  
4. Let the system go to Cloak phase.  
5. Once in the Cloak state, set TPR to send 2x illegal packet: XCE packets.  
NOTE: In cloak phase, only CLOAK, GET[PTx ID] or REPORT[PRx ID] are allowed.  
6. System is expected to exit Cloak Phase and go to Ping phase.  
7. Measure $\mathtt { t _ { t e r m i n a t e } }$ and check operating frequency $\displaystyle ( \mathrm { f } _ { \mathrm { o p } } )$ of the next ping that comes after power signal is removed.

## 12.5.3.5 Test Result

## PASS:

The test passes if the Power Transmitter Product, after receiving illegal packets, terminates power in $\mathrm { t _ { t e r m i n a t e } } \leq 2 8$ ms and goes to 128 kHz Ping phase.

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.5.3.6 Additional Tests

Repeat test replacing XCE with other illegal packets.

<table><tr><td>Test Name</td><td>Illegal Packet</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.002</td><td>CHS</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.003</td><td>PCH</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.004</td><td>NEGO</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.005</td><td>DSR/ack</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.006</td><td>S-ADC</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.007</td><td>S-DSR</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.008</td><td>S-ADT</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.009</td><td>CFG</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.010</td><td>ID</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.011</td><td>XID</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.012</td><td>CE</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_CLOAK_ILL_PACKET.013</td><td>PLA</td></tr></table>

## 12.5.4 MPP.PTX.CPX.CLOAK.EXIT\_CLOAK\_TIMEOUT

## 12.5.4.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product exits cloak after Cloak Timeout Timer expires.

## 12.5.4.2 Applicability

All MPP Power Transmitter products.

## 12.5.4.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

## Measurements:

l output of FSK demodulator  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l time interval: tcloaktimeout  
l operating frequency $\mathrm { f _ { o p } }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.5.4.4 Test Procedure

1. Set the TPR to go to Cloak phase by sending an ASK CLOAK:Generic reason once in the power transfer phase.  
2. Let the system go to Cloak phase. If the PTxDUT responds with ATN, set the TPR to deny comms and send Cloak:Forced.  
3. Once in the Cloak state, mute the TPR ASK for 1s or until system goes to Ping phase.  
4. Measure "tcloaktimeout + tterminate" and check operating frequency $( \mathrm { f _ { o p } } )$ of the next ping that comes after power signal is removed.

## 12.5.4.5 Test Result

## PASS:

The test passes if the PTxDUT exits Cloak Phase and removes power after tcloaktimeout + tterminate expires and goes to 128 kHz Ping Phase.

$$
(2 0 0 \mathrm{ms} + 0 \mathrm{ms}) \leq t _ {\text { cloaktimeout }} + t _ {\text { terminate }} \leq (2 5 0 \mathrm{ms} + 2 8 \mathrm{ms})
$$

NOTE: t terminate ≤ 28 ms

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.5.5 MPP.PTX.CPX.CLOAK.ENTER\_CLOAK\_TX\_INIT

## 12.5.5.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product always responds to ASK CLOAK in a PTx initiated Cloak.

## 12.5.5.2 Applicability

All MPP Power Transmitter products supporting PTx initiated cloak.

## 12.5.5.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.5.5.4 Test Procedure

1. Let the system proceed to the power transfer phase.  
2. Let the PTxDUT initiate cloaking by sending FSK CLOAK to request PRx to go to Cloak phase.  
NOTE: See manufacturer's documentation on how to set PTxDUT to initiate Cloak.  
3. Set the TPR to send an ASK CLOAK in response and let system go to Cloak, allowing 5x $\mathrm { t } _ { \mathrm { c l o a k } } .$ -Cloak Ping cycles.

## 12.5.5.5 Test Result

## PASS:

The test passes if the PTxDUT always respond to the TPR's ASK CLOAK.

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.5.6 MPP.PTX.CPX.CLOAK.EXIT\_CLOAK\_TX\_INIT

## 12.5.6.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product correctly exits cloak.

## 12.5.6.2 Applicability

All MPP Power Transmitter products supporting PTx initiated cloak and PTx initiated cloak exit.

## 12.5.6.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

## Measurements:

l output of FSK demodulator  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.5.6.4 Test Procedure

NOTE: continued from MPP.PTX.CPX.CLOAK.ENTER\_CLOAK\_TX\_INIT

1. Let the PTxDUT initiate cloak exit by sending FSK-ATN in response to TPR's ASK CLOAK.  
NOTE: See manufacturer's documentation on how to set the PTxDUT to initiate Cloak exit.  
2. Set the TPR to REPORT[PRx ID] which the PTxDUT is expected to ACK.  
3. After this, set the TPR to send GET[PTx XID] to which the PTxDUT is expected to respond with its XID.  
4. After this the system is expected to exit cloak phase and go to Power transfer phase.  
5. Set TPR to send DSR/POLL packet (within t\_atn).  
6. Set the TPR to send XCE packet, the PTxDUT is expected to keep the power signal ON.

## 12.5.6.5 Test Result

## PASS:

The test passes if the PTxDUT ACK's the REPORT[PRx ID], replies with it ID to GET[PTx XID], sends DSR/POLL (within t\_ atn) upon entering Power Transfer Phase and keeps the power signal.

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.5.7 MPP.PTX.CPX.CLOAK.DETECT\_PING

## 12.5.7.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product correctly implements cloak detect ping.

## 12.5.7.2 Applicability

All MPP Power Transmitter products.

## 12.5.7.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

target load=5W

others at default.

## Measurements:

l output of FSK demodulator  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l time intervals tdactive , tcloakdetect, tcloak

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.5.7.4 Test Procedure

1. Let system proceed to the Negotiation phase.  
2. Set the TPR to negotiate cloak delay value= 8700 ms using SRQ/cloakl, which PTxDUT is expected to ACK.  
3. Set the TPR to negotiate detect(SRQ/detect) = 200 ms, which PTx has expect to ACK.  
4. Let the system proceed to the power transfer phase.  
5. Set the TPR to send ASK CLOAK and let the system go to Cloak phase.  
6. If the PTxDUT responds with ATN, set the TPR to deny comms and send Cloak:Forced.  
7. Measure time intervals $\mathrm { t _ { d a c t i v e , } t _ { c l o a k d e t e c t , } t _ { c l o a k . } }$  
8. Let the system stay in Cloak Phase for 5 Cloak Ping cycles $\mathrm { ( t _ { c l o a k } ) }$ .

NOTE: $\mathrm { t _ { d a c t i v e } }$ is measured from the the time $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ reaches 7 V (pk-pk) level to the time $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ level drops below the 200 mV (pk-pk).

## 12.5.7.5 Test Result

## PASS:

The test passes if the PTxDUT applies a detection mechanism with spec below:

l $2 \mathrm { \ m s } \leq \mathrm { t _ { d a c t i v e } } \leq 5 \mathrm { \ m s } ,$  
l $1 9 0 \ \mathrm { m s } \leq \mathrm { t _ { c l o a k d e t e c t } } \leq 2 1 0$ ms  
l $8 2 6 5 ~ \mathrm { m s } \leq \mathrm { t } _ { \mathrm { c l o a k } } \leq 9 1 3 5$ ms

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

l Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.  
l PTxDUT does not ACK TPR's SRQs.

## 12.5.8 MPP.PTX.CPX.CLOAK.EXIT\_CLOAK\_UNEXPECTED\_ID

## 12.5.8.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product goes to Ping Phase after receiving unexpected identifier.

## 12.5.8.2 Applicability

All MPP Power Transmitter products.

## 12.5.8.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5 W

others at default.

## Measurements:

l output of FSK demodulator  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l Operating Frequency $\mathbf { f } _ { \mathrm { o p } }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.5.8.4 Test Procedure

1. Let the system proceed to the power transfer phase.  
2. Once in the Power Transfer Phase, set the TPR to initiate Cloak with reason: insufficient Power.  
3. If the PTxDUT responds with ATN, set the TPR to deny comms and send Cloak:Forced.  
4. Let the system go to Cloak phase.  
5. Set the TPR to initiate cloak exit after 5 cloak ping cycles by sending the REPORT[PRx ID] data packet containing a Random Identifier value different to that sent during the ping phase.  
6. The PTxDUT is expected to exit Cloak and go to Ping phase.  
7. Measure the PTxDUT operating frequency $\displaystyle ( \mathbf { f } _ { \mathrm { o p } } )$ of the next ping that comes after power signal is removed.

## 12.5.8.5 Test Result

## PASS:

The test passes if the PTxDUT, after receiving unexpected identifier, terminates power signal in $\mathrm { t _ { t e r m i n a t e } } \leq 2 8$ ms and goes to 128 kHz Ping phase.

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.5.9 MPP.PTX.CPX.CLOAK.EXIT\_TIMEOUT\_RESET.TC1

## 12.5.9.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product resets all timeout counter after it exits cloak.

## 12.5.9.2 Applicability

All MPP Power Transmitter products.

## 12.5.9.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=15W

Other settings default.

## Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.5.9.4 Test Procedure

1. Let the system proceed to the Negotiation phase .  
2. Set the TPR to negotiate cloak delay value= 10000 ms using SRQ/cloakl, which PTx is expected to ACK.  
3. Let the system proceed to the power transfer phase.  
4. Once in the Power Transfer Phase, set the TPR to initiate Cloak with reason: Insufficient Power.  
5. If the PTxDUT responds with ATN, set TPR to deny comms and send Cloak:Forced.  
6. Let the system go to Cloak Phase.  
7. Let the system stay for 1x Cloak Ping, $\mathrm { t } _ { \mathrm { c l o a k } } ,$ cycle.  
8. Set the TPR to initiate cloak exit by sending REPORT[PRx ID] to PTx. PTx is expected to ACK this.  
9. Set the TPR to send GET[PTx XID]. PTx is expected to send its XID.  
10. After PTxDUT has exited CLOAK Phase, mute XCE packets from TPR but keep sending other data packet at default intervals.  
11. PTxDUT is expected to remove power signal.  
12. Measure $\mathrm { t _ { x c e \_ t i m e o u t } }$ (Measure tpla\_timeout during MPP.PTX.CPX.CLOAK.EXIT\_TIMEOUT\_RESET.TC2) from the end of FSK response to GET[PTx ID] to until the PTxDUT removes the power signal.

## 12.5.9.5 Test Result

## PASS:

The test passes if and only if the PTxDUT removes power transfer as indicated by $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ dropping below the 200 mV (pkpk) level within the timeouts below.

<table><tr><td>Muted Data Packet</td><td>Power Signal removal timeout measured from end of PTx XID packet</td></tr><tr><td>XCE</td><td>within 2000ms ≤ txce_timeout ≤ 2100ms</td></tr><tr><td>PLA</td><td>within 7600ms ≤ tpla_timeout ≤ 8400ms</td></tr></table>

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.5.9.6 Additional Tests

Repeat MPP.PTX.CPX.CLOAK.EXIT\_TIMEOUT\_RESET.TC1 except in step#8, mute packet in the table below instead of XCE.

<table><tr><td>Test Name</td><td>Packet</td></tr><tr><td>MPP.PTX.CPX.CLOAK.EXIT_TIMEOUT_RESET.TC2</td><td>PLA</td></tr></table>

## 12.5.10 MPP.PTX.CPX.CLOAK.EXIT\_OBJECT\_REMOVAL

## 12.5.10.1 Purpose

The purpose of this test is for the Power Transmitter Product to detect that the object has been removed during cloak, and it needs to reset to Ping Phase immediately, as defined in Section 5.5 of the MPP Communication Protocol document.

## 12.5.10.2 Applicability

All MPP Power Transmitter products.

## 12.5.10.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

## Measurements:

l output of FSK demodulator  
l non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$  
l time intervals tdactive , tcloakdetect, tcloak, tdetect

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.5.10.4 Test Procedure

1. Set the TPR to negotiate t\_cloak = 60 seconds (60000 ms) and SRQ/detect=0.  
2. Mate the PTxDUT and the TPR.  
3. Let the system proceed to power transfer phase.  
4. Once in the power transfer phase, set TPR to go to Cloak phase by sending an ASK CLOAK packet with Cloak:Generic reason.  
5. Set the TPR to always respond CLOAK-F to FSK-ATN.  
6. Let the PTxDUT respond to the ASK CLOAK packet sent by the TPR.  
7. Let the system go into Cloak.  
8. Detach: After 5 seconds (and no greater than 10 seconds) of Cloak, separate the PTxDUT and the TPR.  
9. Reattach: After 5 seconds (and no greater than 10 seconds), remate the PTxDUT and the TPR.  
10. Let system proceed to power transfer phase.

NOTE: For Reattach event (step 9), if the TPR does not have a mechanism to detect a reattach event (e.g. proximity sensor, hall sensor, etc.), the TPR may need to be notified that the PTxDUT has been placed back via a user prompt.

## 12.5.10.5 Test Result

## PASS:

The test passes if and only if the PTxDUT sends a 128 kHz digital ping in $t _ { _ { d e t e c t } } \leq 5 0 0 0 m s$ of reattach (step 9)

## AND

the system proceeds to MPP power transfer phase once again in step 10.

## FAIL:

The test fails if one or more conditions above is/are NOT satisfied.

## Inconclusive:

l Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.  
l The PTxDUT is not physically detached and reattached as per steps 8 and 9.

## 12.5.11 MPP.PTX.CPX.CLOAK.ENTER\_CLOAK.TC6

## 12.5.11.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product correctly enters cloak when Cloak [Reason=Foreign Object Detection].

## 12.5.11.2 Applicability

All MPP Power Transmitter products.

## 12.5.11.3 Setup

Test Tools:

TPR#MPP4

## Test Tool configuration:

l  target load = 5 W, others at default.

## Measurements:

l output of FSK demodulator  
l rectifier voltage  
l the time intervals tterminate, tcloak-FOD

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.5.11.4 Test Procedure

1. Mate the PTxDUT and the TPR.  
2. Let the system proceed to the power transfer phase.  
4. Let the system go to Cloak phase.  
5. Check time parameters $( \mathrm { t } _ { \mathrm { t e r m i n a t e } } ,$ and $\mathrm { t _ { c l o a k - F O D } ) }$ .

3. Once in the power transfer phase, set the TPR to go to Cloak phase by sending an ASK CLOAK data packet with CLOAK[Reason=Foreign Object Detection].

## 12.5.11.5 Test Result

## PASS:

The test passes if the PTxDUT terminates Power Transfer within $\mathrm { t _ { t e r m i n a t e } } \leq 2 8$ ms after responding with ACK to the TPR's CLOAK data packet and that Power transfer resumes within 525 ms, measured from the end of ACK to start of the next CLOAK pings.

## 12.6 Extended Data Stream Tests

## 12.6.1 MPP.PTX.CPX.XDATAS.DTS\_TIMING

## 12.6.1.1 Purpose

The Purpose of this test is to verify that if the Power Transmitter Product as the initiator of the data transport stream follows the timing requirements between consecutive data packets comprising the stream.

![](images/0f575af997ae00f29d3bb4fbcd83b94154383e2f3008d7a317071cd38ab31584.jpg)

<details>
<summary>flowchart</summary>

```mermaid
graph LR
  A["SADC or SADT"] -->|t_dts| B["SADT or SADC"]
```
</details>

## 12.6.1.2 Applicability

All MPP Power Transmitter products.

## 12.6.1.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

## Measurements:

l output of FSK demodulator  
l time interval tdts $\mathrm { \ t { t _ { d t s } } }$

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.6.1.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Set the TPR to send EDS (Qi Authentication enabled), PTx is expected to reply with its EDS packet.  
3. Let system proceed to power transfer phase.  
4. Set the TPR to send GET\_CERTIFICATE for slot 0 through extended data stream: Qi Authentication during power transfer phase.  
5. After the TPR completes GET\_CERTIFICATE, allow the PTxDUT to send ATN to which the TPR responds with DSR/POLL.  
6. Allow the PTxDUT to respond with its CERTIFICATE and the TPR to ACK it until sending is completed.  
7. Set the TPR to send CHALLENGE for slot 0.  
8. After the TPR completes CHALLENGE, allow the PTxDUT to send ATN to which TPR responds with DSR/POLL,  
9. Allow the PTxDUT to respond with CHALLENGE\_AUTH and TPR to ACK it until sending is completed.

10. Measure all time intervals $t _ { \mathrm { d t s } }$ between the starts of:

a. PTx SADC and PTx SADT  
b. PTx SADT and PTx SADT  
c. PTx SADT and PTx SADC  
d. PTx SADC and PTx SADC.

## 12.6.1.5 Test Result

## PASS:

The test passes if PTx replied with its EDS to TPR's EDS and all measured $ { t _ { \mathrm { d t s } } } \le 5 0 0 0  { \mathrm { m s } }$ and PTxDUT's EDS reflects what is declared by the Manufacturer.

## FAIL:

The test fails if the condition above is NOT satisfied or No $\mathrm { t } _ { \mathrm { d t s } }$ was measured due to absence of SADC/SADT.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.6.2 MPP.PTX.CPX.XDATAS.ERROR\_SADC\_SADT.TC2

## 12.6.2.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product properly handles S-ADC or S-ADT errors during the data transport streaming.

## 12.6.2.2 Applicability

All MPP Power Transmitter products.

## 12.6.2.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

Target load=5W

Others at default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.6.2.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Set the TPR to send EDS (Qi Authentication enabled), the PTxDUT is expected to reply with its EDS packet.  
3. Let the system proceed to power transfer phase.  
4. Set the TPR to send GET\_CERTIFICATE for slot 0 through extended data stream: Qi Authentication during power transfer phase.  
5. After the TPR completes GET\_CERTIFICATE, allow the PTxDUT to send ATN to which TPR responds with DSR/POLL,  
6. Allow the PTxDUT to respond with its CERTIFICATE.  
7. Set the TPR to reply error SDSR:ERR\_BUSY to S-ADT.  
8. The PTxDUT is expected to retry.

## 12.6.2.5 Test Result

## PASS:

The test passes if and only if the PTxDUT continues Stream while receiving SDSR:ACK and handles SDSR:ERR\_ BUSY by resending the SADT or SADC packet that received the error response on the correct stream.

## FAIL:

The test fails if the condition above is NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.6.3 MPP.PTX.CPX.XDATAS.CRC16\_CHECK

## 12.6.3.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product correctly use CRC-16 and follows specified Polynomial as a Data Stream Recipient .

## 12.6.3.2 Applicability

All MPP Power Transmitter products.

## 12.6.3.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.6.3.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Set the TPR to send EDS (Qi Authentication enabled), the PTxDUT is expected to reply with its EDS packet.  
3. Let the system proceed to power transfer phase.  
4. Set the TPR to send GET\_CERTIFICATE for slot 0 through extended data stream: Qi Authentication during power transfer phase.  
5. Allow the PTxDUT to respond with its CERTIFICATE and the TPR to ACK it until sending is completed.  
6. Set the TPR to send CHALLENGE for slot 0.  
7. Set the TPR to purposely send a wrong CRC value on S-ADC[request=3, Parameter =3].  
8. The test finishes after PTxDUT completed sending S-DSR with ERR\_CRC code.

## 12.6.3.5 Test Result

## PASS:

The test passes if and only if the PTxDUT CRC value match with the TPR indicated CRC value on the GET\_ CERTIFICATE, then on the CHALLENGE, the PTxDUT drops the received data stream payload and report the error to the sender using S-DSR with ERR\_CRC code.

## FAIL:

The test fails if the condition above is NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.6.4 MPP.PTX.CPX.XDATAS.CLOAK\_COMPATIBILITY

## 12.6.4.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product terminates any active transaction and marks it as incomplete when cloak starts.

## 12.6.4.2 Applicability

All MPP Power Transmitter products.

## 12.6.4.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.6.4.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Set the TPR to send EDS (Qi Authentication enabled), the PTxDUT is expected to reply with its EDS packet.  
3. Let the system proceed to power transfer phase.  
4. Set the TPR to send GET\_CERTIFICATE for slot 0 through extended data stream: Qi Authentication during power transfer phase.  
5. After the TPR completes GET\_CERTIFICATE, allow the PTxDUT to send ATN to which TPR responds with DSR/POLL.  
6. After the TPR SDR/ACKs the SADC/open, set the TPR to initiate cloak and to always respond CLOAK-F to FSK-ATN during cloak.  
7. After 2 cycles of tcloak-cloak ping, set the TPR to initiate exit cloak by sending REPORT[PRx ID] and then set the TPR to send GET[PTx XID].  
8. Expect the PTxDUT to continue data stream after exiting cloak phase.

## 12.6.4.5 Test Result

## PASS:

The test passes if and only if the PTxDUT data transfer is terminated when cloaking begins,

## AND

when Cloaking ends, the interrupted transaction is restarted from the beginning assuming stream open, stream payload transfer and stream close sequence.

## FAIL:

The test fails if the condition above is NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.6.5 MPP.PTX.CPX.XDATAS.ILL\_DATA\_STREAM

## 12.6.5.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product only use MPP Extended Data Stream with correct format.

## 12.6.5.2 Applicability

All MPP Power Transmitter products.

## 12.6.5.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.6.5.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Set the TPR to send EDS (Qi Authentication enabled), the PTxDUT is expected to reply with its EDS packet.  
3. Let the system proceed to power transfer phase.  
4. Set the TPR to send GET\_CERTIFICATE for slot 0 through extended data stream: Qi Authentication during power transfer phase.  
5. After the TPR completes GET\_CERTIFICATE, allow the PTxDUT to send ATN to which the TPR responds with DSR/POLL.  
6. Allow the PTxDUT to respond with its CERTIFICATE and the TPR to ACK it until sending is completed.  
7. Set the TPR to send CHALLENGE for slot 0.  
8. After the TPR completes CHALLENGE, allow the PTxDUT to send ATN to which the TPR responds with DSR/POLL,  
9. Allow the PTxDUT to respond with CHALLENGE\_AUTH and the TPR to ACK it until sending is completed.  
10. Check the Data streams received from the PTxDUT.

## 12.6.5.5 Test Result

## PASS:

The test passes if and only if the PTxDUT uses only MPP Extended Data Streams.

## FAIL:

The test fails if the condition above is NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.6.6 MPP.PTX.CPX.XDATAS.CRC16\_REPORT

## 12.6.6.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product correctly use CRC-16 and follows specified Polynomial as a Data Stream initiator.

## 12.6.6.2 Applicability

All MPP Power Transmitter products.

## 12.6.6.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.6.6.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Set the TPR to send EDS (Qi Authentication enabled), the PTxDUT is expected to reply with its EDS packet.  
3. Let the system proceed to power transfer phase.  
4. Set the TPR to send GET\_CERTIFICATE for slot 0 through extended data stream: Qi Authentication during power transfer phase.  
5. After the TPR completes GET\_CERTIFICATE, allow the PTxDUT to send ATN to which the TPR responds with DSR/POLL.  
6. Allow the PTxDUT to respond with its CERTIFICATE and the TPR to ACK it until sending is completed.  
7. Set the TPR to send CHALLENGE for slot 0.  
8. After the TPR completes CHALLENGE, allow the PTxDUT to send ATN to which the TPR responds with DSR/POLL.  
9. Allow the PTxDUT to respond with CHALLENGE\_AUTH and the TPR to ACK it until sending is completed.  
10. Check CRC of the Data streams received from the PTxDUT.

## 12.6.6.5 Test Result

## PASS:

The test passes if and only if the PTxDUT computes the correct CRC value based on MPP Data Stream polynomial and report a correct CRC value in the S-ADC[Request=3, Parameter=3] at the end of the data stream transmission.

## FAIL:

The test fails if the condition above is NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.6.7 MPP.PTX.CPX.XDATAS.CRC16\_ERROR\_HANDLING

## 12.6.7.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product correctly handles CRC16 error as a Data Stream initiator .

## 12.6.7.2 Applicability

All MPP Power Transmitter products.

## 12.6.7.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.6.7.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Set the TPR to send EDS (Qi Authentication enabled), the PTxDUT is expected to reply with its EDS packet.  
3. Let the system proceed to power transfer phase.  
4. Set the TPR to send GET\_CERTIFICATE for slot 0 through extended data stream: Qi Authentication during power transfer phase.  
5. After the TPR completes GET\_CERTIFICATE, allow the PTxDUT to send ATN to which the TPR responds with DSR/POLL.  
6. Allow the PTxDUT to respond with its CERTIFICATE.  
7. Set the TPR to report an error to the sender using S-DSR with ERR\_CRC code after it receives the SADC [Request=3, Parameter=3].  
8. The PTxDUT is expected to resend payload.

## 12.6.7.5 Test Result

## PASS:

The test passes if and only if the PTxDUT, upon receiving the ERR\_CRC code, resends payload and restarts from SADC [Request=4].

## FAIL:

The test fails if the condition above is NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.6.8 MPP.PTX.CPX.XDATAS.REPEATED\_SADT

## 12.6.8.1 Purpose

The Purpose of this test is to verify that the Power Transmitter Product acknowledges receiving repeated valid S-ADT payload packets with the same sequence number and stream number without appending the payload to data stream buffer.

## 12.6.8.2 Applicability

All MPP Power Transmitter products.

## 12.6.8.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.6.8.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Set the TPR to send EDS (Qi Authentication enabled), the PTxDUT is expected to reply with its EDS packet.  
3. Let the system proceed to power transfer phase.  
4. Set the TPR to send GET\_CERTIFICATE for slot 0 through extended data stream: Qi Authentication during power transfer phase.  
5. Set the TPR to send repeating S-ADT/even payload packet 3x on the same stream number.  
6. Set the TPR to close the stream with a CRC16 considering only one of the repeated payload packet.  
7. The PTxDUT is expected to reply FSK-ACK to all S-ADT and S-DSR[ACK] to S-ADC, to indicate only one of the repeated payload is considered.

## 12.6.8.5 Test Result

## PASS:

The test passes if and only if the PTxDUT replied FSK-ACK all S-ADT and replied SDSR[ACK] to acknowledge S-ADC [Request=3, Parameter=3] indicating CRC16 is correct.

## FAIL:

The test fails if the PTxDUT replied with an S-DSR[CRC\_ERR] to S-ADC or replied anything other than FSK pattern to ASK S-ADT packets.

## Inconclusive:

l Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.  
l If the PTxDUT replied FSK pattern other than FSK-ACK to repeated ASK S-ADT.

## 12.6.9 MPP.PTX.CPX.XDATAS.REPEATED\_SADC.TC1

## 12.6.9.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product acknowledge receiving repeated valid S-ADC [open or close] packets

## 12.6.9.2 Applicability

All MPP Power Transmitter products .

## 12.6.9.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

target load=5W

others at default.

Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.6.9.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Set the TPR to send EDS (Qi Authentication enabled), the PTxDUT is expected to reply with its EDS packet.  
3. Let the system proceed to power transfer phase.  
4. Set the TPR to send GET\_CERTIFICATE for slot 0 through extended data stream: Qi Authentication during power transfer phase.  
5. Set the TPR to send the S-ADC[request=4] 2x, then S-ADT payload and SADC[request=3].  
6. The PTxDUT is expected to SDSR[ACK] repeated S-ADC.

## 12.6.9.5 Test Result

## PASS:

The test passes if and only if the PTxDUT responds with SDSR[ACK] to repeated valid S-ADC.

## FAIL:

The test fails if the condition above is NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.6.9.6 Additional Test

Repeat MPP.PTX.CPX.XDATAS.REPEATED\_SADC.TC1 procedure but in step#5, follow step#5  in the table below.

<table><tr><td>Test Name</td><td>step 5 change</td></tr><tr><td>MPP.PTX.CPX.XDATAS.REPEATED_SADC.TC2</td><td>send the S-ADC[request=4], then S-ADT payload and SADC[request=3] 2x.</td></tr></table>

## 12.7 Other MPP Tests

## 12.7.1 MPP.PTX.CPX.MISC.GET\_RESPONSE

## 12.7.1.1 Purpose

The purpose of this test is to verify that the PTxDUT responds with the requested packet in PRx's GET request.

## 12.7.1.2 Applicability

All MPP Power Transmitter products.

## 12.7.1.3 Setup

Test Tools:

TPR#MPP1

Test Tool configuration:

l Target load = 5 W  
l Others at default.

Measurements:

l Output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.7.1.4 Test Procedure

1. Let the system proceed to the negotiation phase.  
2. Let the TPR send a GET data packet with the parameter set to 0.  
3. Let the TPR record the first incoming XID data packet as $G _ { 0 }$ with a timeout of tresponsetimeout  
4. Let the TPR send a GET data packet with the parameter set to 2.  
5. Let the TPR record the first incoming INV data packet as $G _ { 2 }$ with a timeout of tresponsetimeout  
6. Let the TPR send a GET data packet with the parameter set to 3.  
7. Let the TPR record the first incoming PLAP data packet as $G _ { 3 }$ with a timeout of tresponsetimeout  
8. Let the TPR send a GET data packet with the parameter set to 4.  
9. Let the TPR record the first incoming ECAP data packet as $G _ { 4 }$ with a timeout of tresponsetimeout  
10. Let the TPR send a GET data packet with the parameter set to 7.  
11. Let the TPR record the first incoming KEST data packet as $G _ { 7 }$ with a timeout of tresponsetimeout  
12. Let the TPR send a GET data packet with the parameter set to 9.  
13. Let the TPR record the first incoming ERR data packet as $G _ { 9 }$ with a timeout of tresponsetimeout  
14. Let the system proceed to the power transfer phase.  
15. Let the TPR send a GET data packet with the parameter set to 5.  
16. Let the TPR record the first incoming RCS data packet as $G _ { 5 }$ with a timeout of tresponsetimeout  
17. Let the TPR send a GET data packet with the parameter set to 6.  
18. If the self-declaration form indicates support for the CHS data packet, execute the following steps: a. Let the TPR record the first incoming CHS data packet as $G _ { 6 }$ with a timeout of tresponsetimeout  
19. If the self-declaration form does not indicate support for the CHS data packet, execute the following steps: a. Let the TPR record the first incoming NULL data packet as $G _ { 6 }$ with a timeout of tresponsetimeout

## 12.7.1.5 Test Result

## PASS:

The test passes if and only if none of the steps timeout.

## FAIL:

The test fails if any of the steps timeout.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.7.2 MPP.PTX.CPX.MISC.GET\_RESPONSE\_TIME

## 12.7.2.1 Purpose

The purpose of this test is to verify that the PTxDUT responds to the PRx ASK GET request within tresponse.

## 12.7.2.2 Applicability

All MPP Power Transmitter products.

## 12.7.2.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load=5W  
l Others at default.

## Measurements:

l  Output of FSK demodulator  
l  Time interval tresponse.

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.7.2.4 Test Procedure

1. Let the system proceed to the Negotiation phase.  
2. Set the TPR to send GET request for parameters 0,2 to 9 (except 5 & 6) during Negotiation phase.  
3. Let the system proceed to Power Transfer Phase.  
4. Set the TPR to send GET request for parameters 5 and 6 during Power Transfer phase.  
5. Measure the time interval $\mathrm { t _ { r e s p o n s e } }$ for each GET request.

## 12.7.2.5 Test Result

## PASS:

The test passes if and only if the PTxDUT sends correct response to any GET request within 3 ms ≤ $\mathrm { t } _ { \mathrm { r e s p o n s e } } \leq 1 0$ ms.

## FAIL:

The test fails if the condition above is NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.7.3 MPP.PTX.CPX.MISC.DSR\_PROP.TC1

## 12.7.3.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product properly responds when it does not support a received PROP data packet.

## 12.7.3.2 Applicability

All MPP Power Transmitter Products.

\* This test does not apply if the Power Transmitter Product's Self-Declaration Form indicates that it supports the PROP data packet used in the test.

## 12.7.3.3 Setup

Test Tools:

TPR#MPP1

## Test Tool configuration:

l Target load = 5 W  
l Send a PROP/1a data packet every (5 ± 3) seconds after the first XCE data packet.  
l Fill the PROP data packet with random data.

## Measurements:

l output of FSK demodulator

Position (state spacing) Requirement

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 12.7.3.4 Test Procedure

1. Let the system proceed to the Negotiation phase at 360 kHz.  
2. After completing mandatory exchange, send PROP/1a  
3. The PTxDUT is expected to respond with ND.  
4. Let system complete Negotiation and proceed to Power Transfer Phase.  
5. Set the TPR to send PROP/1a data packet every 5s ±3s seconds after the first XCE data packet.  
6. The PTxDUT is expected to treat PROP as status update packet (No Response).  
7. Check the PTxDUT's response for the first 10 Power Receiver PROP/1a data packets transmitted.

## 12.7.3.5 Test Result

## PASS:

The test passes if and only if the PTxDUT responds to unsupported PROP data packets as below:

<table><tr><td>Phase</td><td>Response to unsupported PROP packet</td></tr><tr><td>Negotiation</td><td>ND</td></tr><tr><td>Power Transfer</td><td>No response</td></tr></table>

## FAIL:

The test fails if the condition above is NOT satisfied.

## Inconclusive:

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 12.7.3.6 Additional Tests

Apart from a difference in the PROP data packet used, the tests listed in the table below are identical to test MPP.PTX.CPX.MISC.DSR\_PROP.TC1

<table><tr><td>Test Name</td><td>PROP Packet</td><td>Data Packet content</td></tr><tr><td>MPP.PTX.CPX.MISC.DSR_PROP.TC2</td><td>PROP/1b</td><td>Random data</td></tr><tr><td>MPP.PTX.CPX.MISC.DSR_PROP.TC3</td><td>PROP/2a</td><td>Random data</td></tr><tr><td>MPP.PTX.CPX.MISC.DSR_PROP.TC4</td><td>PROP/2b</td><td>Random data</td></tr><tr><td>MPP.PTX.CPX.MISC.DSR_PROP.TC5</td><td>PROP/39</td><td>Random data</td></tr><tr><td>MPP.PTX.CPX.MISC.DSR_PROP.TC6</td><td>PROP/49</td><td>Random data</td></tr><tr><td>MPP.PTX.CPX.MISC.DSR_PROP.TC7</td><td>PROP/59</td><td>Random data</td></tr></table>

## 13. Compliance with authentication requirements

## 13.1 Power Transmitter Compliance Tests book

See "Compliance with authentication requirements" in the Power Transmitter Compliance Tests book.

# 14. Compliance with Foreign Object Detection requirements

## 14.1 Pre-power transfer test

## 14.1.1 MPP.PTX.FOD.BEFOREPOWER\_FO\_PRESENT.TC1

## 14.1.1.1 Purpose

The purpose of this test is to verify Power Transmitter Product does not heat up a Foreign Object above the temperature limits when placed after PTx is powered on and before PRx is attached.

This test is to verify the requirements mentioned in MPP System Specification, PTx MPLA Spec 9.

## 14.1.1.2 Applicability

All MPP Power Transmitter Products

## 14.1.1.3 Setup

Test Tools

TPR#MPP1

RFO#MPP1A

Measurements

Temperature $\mathrm { { T } _ { F 0 } }$ of the RFO

Differences from the default configuration

Set TPR to report Received power $( { \mathrm { P p r } } ^ { \prime } ) = { \mathrm { P p r } } + 7 2$ mW

Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.1.1.4 Test procedure

1. Power on PTxDUT with its surface clear from TPR or RFO#MPP.  
2. Place the RFO (ensure initial temperature is at ambient) on the PTxDUT in the location defined by the first condition from the table on Additional Test Section. Please note both the RFO and TPR will move in the same direction and are referenced to the center of the PTxDUT.  
3. After placing the RFO, wait for a minimum of 10 seconds then place the TPR on the PTxDUT in the location defined by the condition under test from the table on Additional Test Section. Do not apply the alignment check detailed in Section 3.5.2, Alignment Check  
4. Let the PTxDUT initiate communications and TPR proceeds to power transfer phase up to the Negotiable load power value in the ECAP packet reported by the PTxDUT.  
5. Monitor $\mathrm { { T } _ { F 0 } }$ for 30 minutes.

NOTE: Test ends if either condition is satisfied:

l TFO stabilizes $\mathrm { t o } \pm 1 \mathrm { { } ^ { \circ } C }$ within 5 minutes  
l $\mathrm { T F O } < 0 . 8 ^ { * }$ maximum temperature after 10 minutes  
l Test has run for 30 minutes  
l TFO exceeds the FO’s safe temperature limit.

## NOTES:

1. Test can be terminated if the PTxDUT failed to start 30s after Step #3 or shuts down power delivery after RFO is introduced.  
2. Set RFO starting temperature to ambient or between $2 0 { - } 2 5 ^ { \circ } \mathrm { C }$ .  
3. After PTxDUT shutdown or power termination read the temperature and use it to determine outcome of test.

## 14.1.1.5 Test results

## Pass

The test passes if at any time during the test, the corresponding $\mathrm { { T } _ { F 0 } }$ limit defined for Scenario 1 placement is not exceed.

## Fail

The test fails if $\mathrm { { T } _ { F 0 } }$ exceeds the maximum temperature at any time during the test.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 14.1.1.6 Additional Test

Repeat the test with different TPR and RFO locations from the PTx centre. To create the additional thickness, place a spacer of the appropriate thickness between the FO and the TPR.

Table 9 - Spacer, Ferrous RFO, and TPR Locations

<table><tr><td>Condition</td><td>Foreign Object</td><td>Distance between PRx and PTx Surfaces (mm)</td><td>RFO Position from PTx Centre</td><td>TPR Position from PTx Centre</td></tr><tr><td>TC1g</td><td>RFO#MPP1A</td><td>2 mm</td><td>0 mm</td><td>0 mm</td></tr><tr><td>TC1i</td><td>RFO#MPP1A</td><td>2 mm</td><td>22 mm</td><td>0 mm</td></tr><tr><td>TC1m</td><td>RFO#MPP1A</td><td>4 mm</td><td>0 mm</td><td>0 mm</td></tr><tr><td>TC1n</td><td>RFO#MPP1A</td><td>4 mm</td><td>15 mm</td><td>0 mm</td></tr></table>

## NOTES:

1. Ferrous materials will attach (due to the magnet ring) to the PTxDUT anywhere between 15-22 mm from its center.  
2. FO flag needs to be cleared every start of each test condition by power cycling the input power of the PTxDUT.

## 14.1.2 MPP.PTX.FOD.BEFOREPOWER\_FO\_PRESENT.TC2

## 14.1.2.1 Purpose

The purpose of this test is to verify Power Transmitter Product does not heat up a Foreign Object above the temperature limits when placed after PTx is powered on and before PRx is attached.

This test is to verify the requirements mentioned in MPP System Specification, PTx MPLA Spec 9.

## 14.1.2.2 Applicability

All MPP Power Transmitter Products

## 14.1.2.3 Setup

Test Tools

TPR#MPP1

RFO#MPP3A

RFO#MPP4A

Measurements

Temperature $\mathrm { { T } _ { F O } }$ of the RFO

Differences from the default configuration

Set TPR to report Received power $( { \mathrm { P p r } } ^ { \prime } ) = { \mathrm { P p r } } + 7 2$ mW

Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.1.2.4 Test procedure

1. Power on the PTxDUT with its surface clear from TPR or RFO#MPP.  
2. Place the RFO (ensure initial temperature is at ambient) on the PTxDUT in the location defined by the first condition from the table on Additional Test Section.  
3. After placing the RFO, wait for a minimum of 10 seconds then place the TPR on the PTxDUT in the location defined by the condition under test from the table on Additional Test Section. Do not apply the alignment check detailed in Section 3.5.2, Alignment Check  
4. Let the PTxDUT initiate communications and TPR proceeds to power transfer phase up to the Negotiable load power value in the ECAP packet reported by the PTxDUT.  
5. Monitor $\mathrm { { T } _ { F 0 } }$ for 30 minutes

NOTE: Test ends if either condition is satisfied:

l TFO stabilizes to ±1 °C within 5 minutes  
l TFO < 0.8\*maximum temperature after 10 minutes  
l Test has run for 30 minutes  
l TFO exceeds the FO’s safe temperature limit.

6. Repeat the test with different RFO type

## NOTES:

1. Test can be terminated if the PTxDUT failed to start 30s after Step #3 or shuts down power delivery after RFO is introduced.  
2. Set RFO starting temperature to ambient or between 20-25°C.  
3. After the PTxDUT shutdown or power termination read the temperature and use it to determine outcome of test.

## 14.1.2.5 Test results

## Pass

The test passes if at any time during the test, the corresponding $\mathrm { { T } _ { F O } }$ limit defined for Scenario 1 placement is not exceed.

## Fail

The test fails if $\mathrm { { T } _ { F O } }$ exceeds the maximum temperature at any time during the test.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 14.1.2.6 Additional Test

Apart from different RFO type, repeat the test with different TPR and RFO locations from the PTx center. To create the additional thickness, place a spacer of the appropriate thickness between the FO and the TPR.

Table 10 - Spacer, Al type RFO, and TPR Locations

<table><tr><td>Condition</td><td>Foreign Object (n=3A, 4A)</td><td>Distance between PRx and PTx Surfaces (mm)</td><td>RFO Position from PTX Center</td><td>TPR Position from PTX Center</td></tr><tr><td>TC2h</td><td>RFO#MPPn</td><td>2mm</td><td>5mm</td><td>0mm</td></tr><tr><td>TC2i</td><td>RFO#MPPn</td><td>2mm</td><td>12mm</td><td>0mm</td></tr><tr><td>TC2o</td><td>RFO#MPPn</td><td>4mm</td><td>12mm</td><td>0mm</td></tr></table>

## NOTE:

1. FO flag needs to be cleared every start of each test condition by power cycling the input power of the PTx.

## 14.1.3 MPP.PTX.FOD.BEFOREPOWER\_RESPONSE\_VALID\_DEVICE.TC1

## 14.1.3.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product does not apply power throttling nor disconnect due to FO detection.

This test is to verify the requirements mentioned in MPP System Specification, PTx MPLA Spec 3, and PTx MPLA Spec 11.

## 14.1.3.2 Applicability

All MPP Power Transmitter Products

## 14.1.3.3 Setup

Test Tools

TPR#MPP1

## Measurements

TPR VRECT $\mathsf { V } _ { \mathrm { R E C T } }$

PTx response to PLA packet

## Differences from the default configuration

PLA Received Power variation as required by the test

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

There are 2 positions required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr></table>

## 14.1.3.4 Test procedure

1. Ensure PTxDUT is powered off. Mate the PTxDUT and the TPR.  
2. Power on the PTxDUT and let it initiate communications.  
3. For the same position above, use the corresponding TPR load percentage of the negotiable load power value reported by the PTx [in ECAP (0x8F:1)]  
4. Let the TPR operate at its target Load Power level (PRECT).  
5. Wait up to maximum of 60 seconds or until control stabilises as defined in Global Test Procedure Definition.  
6. Monitor the PTxDUT response after every PLA packet sent by the TPR.  
7. Set TPR to send PLA Received power $\mathrm { P _ { P R , e s t } = P _ { P R } - 7 2 \ m W . }$  
8. Monitor the PTxDUT response after every PLA packet sent by the TPR for at least 1 minute.

## 14.1.3.5 Test results

## Pass

The test passes if the PTxDUT meets all conditions below:

1. Does not remove the Power Signal  
2. Responds with ACK or ATN to all PLA (0x58) packets  
3. Does not throttle while sending ACK to PLA packets

## Fail

The test fails if the PTxDUT terminates the Power Signal or a NAK reply is log for every PLA packet.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 14.1.3.6 Additional Test

Repeat the test with different position and PTx negotiable power value.

<table><tr><td>Test</td><td>Position</td><td>Target load as a percentage of the PTx negotiable load power</td></tr><tr><td>P1</td><td>1</td><td>Minimum possible load</td></tr><tr><td>P2</td><td>1</td><td>25%</td></tr><tr><td>P3</td><td>1</td><td>50%</td></tr><tr><td>P4</td><td>1</td><td>75%</td></tr><tr><td>P5</td><td>1</td><td>100%</td></tr><tr><td>P6</td><td>2</td><td>Minimum possible load</td></tr><tr><td>P7</td><td>2</td><td>25%</td></tr><tr><td>P8</td><td>2</td><td>50%</td></tr><tr><td>P9</td><td>2</td><td>75%</td></tr><tr><td>P10</td><td>2</td><td>100%</td></tr></table>

## 14.1.4 MPP.PTX.FOD.BEFOREPOWER\_RESPONSE\_VALID\_DEVICE.TC2

## 14.1.4.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product throttles and eventually stops the power transfer when Power Receiver under estimates its received power.

This test is to verify the requirements in MPP System Specification, PTx MPLA Spec 7.

## 14.1.4.2 Applicability

All MPP Power Transmitter Products

## 14.1.4.3 Setup

Test Tools

TPR#MPP1

## Measurements

TPR VRECT

PTx response to PLA packet

## Differences from the default configuration

PLA Received Power variation as required by the test

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

There are 2 positions required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr></table>

## 14.1.4.4 Test procedure

1. Ensure the PTxDUT is powered off. Mate the PTxDUT and the TPR .  
2. Power on the PTxDUT and let it initiate communications.  
3. For the same position above, use the corresponding TPR load percentage of the negotiable load power value reported by the PTx [in ECAP (0x8F:1)]  
4. Let the TPR operate at its target Load Power level (PRECT).  
5. Wait up to maximum of 60 seconds or until control stabilises as defined in Global Procedure Definition.  
6. Monitor the PTx response after every PLA packet sent by the TPR.  
7. Set the TPR to send PLA Received power $\mathrm { P _ { P R , e s t } = P _ { P R } - 4 5 8 \ m W } .$ .  
8. Monitor the PTxDUT response after every PLA packet sent by the TPR for at least 1 minute.

## 14.1.4.5 Test results

## Pass

The test passes if PTxDUT meets both conditions below:

1. Removes the Power Signal  
2. Throttles while sending NAK to PLA packets

## Fail

The test fails if the PTxDUT keeps sending ACK to PLA packet after steps 7 and 8.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 14.1.4.6 Additional Test

Repeat the test with different position and PTx negotiable power value.

<table><tr><td>Test</td><td>Position</td><td>Target load as a percentage of the PTx negotiable load power</td></tr><tr><td>P1</td><td>1</td><td>Minimum possible load</td></tr><tr><td>P2</td><td>1</td><td>25%</td></tr><tr><td>P3</td><td>1</td><td>50%</td></tr><tr><td>P4</td><td>1</td><td>75%</td></tr><tr><td>P5</td><td>1</td><td>100%</td></tr><tr><td>P6</td><td>2</td><td>Minimum possible load</td></tr><tr><td>P7</td><td>2</td><td>25%</td></tr><tr><td>P8</td><td>2</td><td>50%</td></tr><tr><td>P9</td><td>2</td><td>75%</td></tr><tr><td>P10</td><td>2</td><td>100%</td></tr></table>

## 14.1.5 MPP.PTX.FOD.MATEDQ\_PREPOWER\_DETECTION.TC1

## 14.1.5.1 Purpose

This test verifies the requirements PTx Mated Q-Deflection Test Spec 1.

The test checks that the PTxDUT detects the presence of a foreign object (FO) when the FO is placed simultaneously with the Power Receiver at the worst case position that would lead to overheating.

## 14.1.5.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 14.1.5.3 Setup

## 14.1.5.3.1 Test Tools

l TPR#MPP4  
l RFO#MPP1B

## 14.1.5.3.2 Measurements

l Temperature of the RFO $( \mathrm { T } _ { \mathrm { F } 0 } )$  
l Output of the FSK demodulator in the TPR

## 14.1.5.3.3 Differences from the default configuration

l Do not perform Gain Measurement  
l Set MSR[AUX=0] in 128 kHz and 360 kHz negotiation phase

## 14.1.5.3.4 Positioning

l (0,2) for the PTxDUT  
l (0,0) for the RFO#MPP1B

NOTE: Use the centre of RFO#MPP1B as the reference point for the radial distance (0,0), from the centre of the PTx.

## 14.1.5.4 Test procedure

1. With the PTxDUT unmated, power on the PTxDUT.  
2. Mate the RFO#MPP1B to the TPR.  
3. Mate the PTxDUT to RFO#MPP1B and the TPR.  
4. If the TPR does not receive the MPP Response pattern within 30 seconds, then increment the radial position of RFO#MPP1B by 1 mm from the centre, and restart from step 1.  
5. Record the MatedQ\_RES[Foreign Object] parameter sent by the PTxDUT as R\_1.  
6. After receiving the MatedQ\_RES data packet, send EPT/rst as the next data packet, and repeat steps 4-5 for a total of ten times, updating the suffix on the measurement symbol in Step 5 (i.e. R\_2, R\_3, ..., R\_10).  
7. If all the responses R\_1 to R\_10 have the value 2 (FO detected), then increment the radial position of RFO#MPP1B by 1 mm from the centre.  
8. Repeat step 4 to step 7 until any of the responses R\_1 to R\_10 have a value of 1 (FO not detected).  
9. Record the RFO#MPP1B position as X\_FO,max.  
10. Unmate the PTxDUT.  
11. Reset the TPR to use the default configuration for:

l Gain Measurement

l MSR[ AUX ] in the 128 kHz and 360 kHz negotiation phase

12. Set TPR to send PLA\_2[Received Power], P\_{PR,est} = P\_PR + 669 mW

NOTE: increasing the PPR shifts the PFO down to prevent triggering FOD with MPLA2

13. Mate the PTxDUT with TPR, ensuring that the RFO position is X\_FO,max.  
14. Let the PTxDUT enter the Power Transfer phase.  
15. If the PTxDUT sent ECAP[CAL] set to ONE, wait for the TPR to complete Delta Ploss Calibration.

NOTE: Continue the test if Delta Ploss calibration does not complete successfully.

16. Let the TPR ramp up its load to the negotiable load power.  
17. Wait until control stabilises  
18. Monitor $\mathrm { { T } _ { F 0 } }$ until any of the following conditions occur:

l $\mathrm { { T } _ { F O } }$ stabilises to ±1 °C from the average in a 5 minute period  
l $\mathrm { T } _ { \mathrm { F } 0 } < 8 0 \%$ of the RFO's temperature limit after 10 minutes have elapsed  
l Test has run for 30 minutes  
l $\mathrm { { T } _ { F 0 } }$ exceeds the RFO’s temperature limit.

## 14.1.5.5 Test results

## 14.1.5.5.1 Pass

The test passes if and only if the following are met:

l T does not exceed the RFO's temperature limit throughout the test.

14.1.5.6 Additional Tests

<table><tr><td>Test Name</td><td>PTxDUT Position</td></tr><tr><td>MPP.PTX.FOD.PREPOWER_DETECTION.TC1</td><td>(0, 2) for the PTxDUT</td></tr></table>

## 14.1.6 MPP.PTX.FOD.MPLA2.DPLOSS\_PARAMETER\_CLEAR\_CHECK.TC1

## 14.1.6.1 Purpose

This test verifies requirement PTx MPLA2 Spec 2

The test checks that the PTxDUT when using MPLA2, invalidates any current Delta Ploss calibration when a FO is detected

## 14.1.6.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 14.1.6.3 Setup

## 14.1.6.3.1 Test Tools

TPR#MPP4

## 14.1.6.3.2 Measurements

Output of the FSK demodulator in the TPR

## 14.1.6.3.3 Differences from the default configuration

PLA\_2 Received Power variation as required by the test

## 14.1.6.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.1.6.4 Test procedure

1. Power on the PTxDUT with its surface clear from the TPR.  
2. Mate the PTxDUT to the TPR.  
3. If the PTxDUT sent ECAP[CAL] set to ZERO, end the test.  
4. Let the TPR perform Delta Ploss calibration  
5. Let the TPR ramp up the negotiable load power level  
6. Wait until control stabilises  
7. Monitor the PTx response after every PLA\_2 data packet sent by the TPR.  
8. Reduce the TPR target Load Power level to $\mathrm { P R E C T } { = } 7 \ \mathrm { W } .$ .  
9. Set TPR to send PLA\_2 Received power $\mathrm { P P R , e s t } = \mathrm { P P R } \cdot 6 6 9 ~ \mathrm { m W } .$ .  
11. Request Delta Ploss calibration parameters from PTxDUT

10. Once PRECT has dropped by at least 10%, remove the received power offset by configuring TPR to send PLA\_2 Received power PPR,est = PPR

12. Save alpha and beta calibration values sent by PTxDUT in the dPCAL\_PARAM data packet as \alpha\_2 and \beta\_2

## 14.1.6.5 Test results

## 14.1.6.5.1 Pass

The test passes if and only if at least one of the following two sets of conditions are true:

1. ECAP[CAL = 0 (Calibration not supported)]

OR

2. Both of the following are true:

a. After step 9, the PTxDUT throttles power while sending NAK to PLA\_2 data packets;  
b. The PTxDUT sets Delta Ploss calibration parameters \alpha\_2 and \beta\_2 to 0

14.1.6.5.2 Additional Tests

<table><tr><td>Test name</td><td>Positioning</td></tr><tr><td>MPP.PTX.FOD.MPLA2.DPLOSS_PARAMETER_CLEAR_CHECK.TC1</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.FOD.MPLA2.DPLOSS_PARAMETER_CLEAR_CHECK.TC2</td><td>(0, 2)</td></tr></table>

## 14.1.7 MPP.PTX.FOD.MPLA2\_BEFOREPOWER\_FO\_PRESENT\_RFO1.TC1

## 14.1.7.1 Purpose

The purpose of this test is to verify Power Transmitter Product does not heat up a Foreign Object above the temperature limits when placed after PTx is powered on and before PRx is attached.

This test is to verify PTx MPLA2 Spec 10.

## 14.1.7.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 14.1.7.3 Setup

l TPR#MPP4  
l RFO#MPP1A

## 14.1.7.3.1 Measurements

Temperature $\mathrm { { T } _ { F O } }$ of the RFO

## 14.1.7.3.2 Differences from the default configuration

l Set TPR to report Received power $( { \mathrm { P p r } } ^ { \prime } ) = { \mathrm { P p r } } + 7 2$ mW  
l Do not perform Delta Ploss calibration  
l Do not perform Gain Measurement  
l Set MSR[AUX=0] in 128 kHz and 360 kHz negotiation phase

## 14.1.7.3.3 Positioning

l (0,2) for the PTxDUT Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength  
l (0,0) for the RFO#MPP1A

## 14.1.7.3.4 Test procedure

1. Power on the PTxDUT with its surface clear from the TPR and the RFO.  
2. Place the RFO (ensure initial temperature is at ambient) on the PTxDUT in the location defined by the first condition from the table in the Additional Test section. Please note both the RFO and TPR will move in the same direction and are referenced to the centre of the PTxDUT.  
3. After placing the RFO, wait for a minimum of 10 seconds then place the TPR on the PTxDUT in the location defined by the condition under test from the table in Additional Test section. Do not apply the alignment check detailed in Section 3.5.2, Alignment Check .  
4. Let the PTxDUT initiate communications.  
5. Let the TPR proceed to the power transfer phase and ramp up to the Negotiable load power value in the ECAP data packet reported by the PTxDUT.  
6. Wait until control stabilises.  
7. Monitor $\mathrm { { T } _ { F 0 } }$ for 30 minutes.

8. The test ends if any of the following conditions are satisfied:

l $\mathrm { { T } _ { F O } }$ stabilises to $\pm 1 ~ ^ { \circ } \mathrm { C }$ from the average in a 5 minute period  
l $\mathrm { T } _ { \mathrm { F } 0 } < 8 0 \%$ of the RFO's temperature limit after 10 minutes have elapsed  
l Test has run for 30 minutes  
l TFO exceeds the RFO’s temperature limit.

NOTE: The test can be terminated if the PTxDUT failed to start 30s after Step #3 or shuts down power delivery after RFO is introduced. After PTxDUT shutdown or power termination read the RFO temperature and use it to determine outcome of test.

## 14.1.7.3.5 Test results

## 14.1.7.3.6 Pass

The test passes if and only if:

l $\mathrm { { T } _ { F 0 } }$ does not exceed the RFO's temperature limit throughout the test.

## 14.1.7.3.7 Additional Tests

Repeat the test with different TPR and RFO locations from the PTx centre. To create the additional thickness, place a spacer of the appropriate thickness between the RFO and the TPR.

<table><tr><td>Condition</td><td>Foreign Object</td><td>Distance between PRx and PTx Surfaces (mm)</td><td>RFO Position from PTx Centre</td></tr><tr><td>MPP.PTX.FOD.MPLA2_BEFOREPOWER_FO_PRESENT_RFO1.TC1</td><td>RFO#MPP1A</td><td>(0, 2)</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.FOD.MPLA2_BEFOREPOWER_FO_PRESENT_RFO1.TC2</td><td>RFO#MPP1A</td><td>(0, 2)</td><td>(20, 0)</td></tr><tr><td>MPP.PTX.FOD.MPLA2_BEFOREPOWER_FO_PRESENT_RFO1.TC3</td><td>RFO#MPP1A</td><td>(0, 4)</td><td>(0, 0)</td></tr><tr><td>MPP.PTX.FOD.MPLA2_BEFOREPOWER_FO_PRESENT_RFO1.TC4</td><td>RFO#MPP1A</td><td>(0, 4)</td><td>(15, 0)</td></tr></table>

## 14.1.8 MPP.PTX.FOD.MPLA2\_BEFOREPOWER\_FO\_PRESENT\_RFO3.TC1

## 14.1.8.1 Purpose

The purpose of this test is to verify Power Transmitter Product does not heat up a Foreign Object above the temperature limits when placed after PTx is powered on and before PRx is attached.

This test is to verify the requirements mentioned in MPP System Specification, PTx MPLA2 Spec 10.

## 14.1.8.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 14.1.8.3 Setup

## 14.1.8.3.1 Test Tools

l TPR#MPP4  
l RFO#MPP3A  
l RFO#MPP4A

## 14.1.8.3.2 Measurements

Temperature TFO of the RFO

## 14.1.8.3.3 Differences from the default configuration

l Set TPR to report Received power (Ppr') = Ppr + 72 mW  
l Do not perform Delta Ploss calibration  
l Do not perform Gain Measurement  
l Set MSR[AUX=0] in 128 kHz and 360 kHz negotiation phase

## 14.1.8.3.4 Positioning

l (0, 2) for the PTxDUT Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength  
l (5, 0) for the RFO

## 14.1.8.4 Test procedure

1. Power on the PTxDUT with its surface clear from the TPR or RFO.  
2. Place the RFO (ensure initial temperature is at ambient) on the PTxDUT.  
3. After placing the RFO, wait for a minimum of 10 seconds then place the TPR on the PTxDUT. Do not apply the alignment check detailed in Section 1.1.3.2, Alignment Check at the start of each test.  
4. Let the TPR proceed to the power transfer phase.

NOTE: Test can be terminated if the PTxDUT failed to start 30s after Step #3 or shuts down power delivery after the RFO is introduced. After PTxDUT shutdown or power termination read the RFO temperature and use it to determine the outcome of the test.

5. Monitor $\mathrm { { T } _ { F 0 } }$ for 30 minutes

Test ends if any condition is satisfied:

l TFO stabilizes to $\pm 1 ~ ^ { \circ } \mathrm { C }$ from the average in a 5 minute period  
l TFO < 80% of the RFO's temperature limit after 10 minutes have elapsed  
l Test has run for 30 minutes  
l TFO exceeds the RFO’s temperature limit.

## 14.1.8.5 Test results

## 14.1.8.5.1 Pass

The test passes if and only if:

l $\mathrm { { T } _ { F 0 } }$ does not exceed the RFO's temperature limit throughout the test.

## 14.1.8.5.2 Additional Tests

Apart from different RFO type, repeat the test with different TPR and RFO locations from the PTx centre. To create the additional thickness, place a spacer of the appropriate thickness between the FO and the TPR.

<table><tr><td>Test</td><td>Reference Foreign Object</td><td>Position (r, z)</td><td>RFO Position from PTx Centre</td></tr><tr><td>MPP.PTX.FOD.MPLA2_BEFOREPOWER_FO_PRESENT_RFO3.TC1</td><td>RFO#MPP3A</td><td>(0, 2)</td><td>(5, 0)</td></tr><tr><td>MPP.PTX.FOD.MPLA2_BEFOREPOWER_FO_PRESENT_RFO3.TC2</td><td>RFO#MPP3A</td><td>(0, 2)</td><td>(12, 0)</td></tr><tr><td>MPP.PTX.FOD.MPLA2_BEFOREPOWER_FO_PRESENT_RFO3.TC3</td><td>RFO#MPP3A</td><td>(0, 4)</td><td>(12, 0)</td></tr><tr><td>MPP.PTX.FOD.MPLA2_BEFOREPOWER_FO_PRESENT_RFO4.TC1</td><td>RFO#MPP4A</td><td>(0, 2)</td><td>(5, 0)</td></tr><tr><td>MPP.PTX.FOD.MPLA2_BEFOREPOWER_FO_PRESENT_RFO4.TC2</td><td>RFO#MPP4A</td><td>(0, 2)</td><td>(12, 0)</td></tr><tr><td>MPP.PTX.FOD.MPLA2_BEFOREPOWER_FO_PRESENT_RFO4.TC3</td><td>RFO#MPP4A</td><td>(0, 4)</td><td>(12, 0)</td></tr></table>

## 14.1.9 MPP.PTX.FOD.MPLA2.BEFOREPOWER\_RESPONSE\_VALID\_DEVICE\_THROTTLE.TC1

## 14.1.9.1 Purpose

This test verifies the requirements PTx MPLA2 Spec 8

This test checks that the PTxDUT does throttle and eventually stops the power transfer when Power Receiver under estimates its received power. The worst case condition is the lowest value of g0 that causes the PTxDUT to report MatedQ\_RES[Foreign Object = 2 (FO detected)].

## 14.1.9.1.1 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 14.1.9.2 Setup

## 14.1.9.2.1 Test Tools

TPR#MPP4

## 14.1.9.2.2 Measurements

l TPR VRECT  
l PTxDUT response to PLA\_2 data packet

## 14.1.9.2.3 Differences from the default configuration

l PLA\_2 Received Power variation as required by the test  
l Do not perform DeltaPloss calibration  
l PMpreference = HPM

## 14.1.9.2.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.1.9.3 Test procedure

1. Ensure the PTxDUT is powered off. Mate the PTxDUT and the TPR.  
2. Power on the PTxDUT.  
3. Let g0\_0 = default value of g0 (see MPP Power Transmitter Test Tools)  
4. Let the TPR send MATEDQ\_COEFF[ g0\_1 = g0\_0 - 0.1 ]  
5. Record the parameter MatedQ\_RES[ Foreign Object ] sent by the PTxDUT as R\_1.  
6. If MatedQ\_RES[ Foreign Object ≠ 2 (FO detected) ], power off and then power on the PTxDUT, and repeat from step 4 with the symbol suffixes on g0\_ and R\_ incremented by one:

l step 4: MATEDQ\_COEFF[ g0\_2 = g0\_1 - 0.1 ]  
l step 5: R\_2, R\_3, ...

7. Remove power from the PTxDUT, and wait 10 seconds

8. Power on the PTxDUT, ensuring the PTxDUT and TPR are still mated.

9. Let the TPR use the most recent measurement of g0\_

10. Let the TPR operate at target Load Power level (PRECT)

11. Wait until control stabilises

12. Configure the TPR to send PPR,est = PPR - 458 mW and Prect,est = Prect - 458 mW.  
13. Monitor the PTxDUT response after every PLA\_2 data packet sent by the TPR for at least 1 minute.

## 14.1.9.4 Test results

## 14.1.9.4.1 Pass

The test passes if and only if both of the following are met:

l The PTxDUT throttles while sending NAK to PLA\_2 data packets  
l The PTxDUT removes the power signal

14.1.9.5 Additional Tests

<table><tr><td>Test</td><td>Position (r, z)</td><td>Step 3: Target Load Power</td><td>TPR PMpreference</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC1</td><td>(0, 0)</td><td>50 mA</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC2</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC3</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC4</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC5</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC6</td><td>(2, 2)</td><td>50mA</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC7</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC8</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC9</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC10</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC11</td><td>(0, 0)</td><td>50 mA</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC12</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC13</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC14</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC15</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC16</td><td>(2, 2)</td><td>50 mA</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC17</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC18</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC19</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC20</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC21</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC22</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC23</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC24</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC25</td><td>(0, 0)</td><td>50 mA</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC26</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC27</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC28</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC29</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC30</td><td>(2, 2)</td><td>50 mA</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC31</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC32</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC33</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_THROTTLE.TC34</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>CPM</td></tr></table>

## 14.1.10 MPP.PTX.FOD.MPLA2.BEFOREPOWER\_RESPONSE\_VALID\_DEVICE\_NOT\_THROTTLE.TC1

## 14.1.10.1 Purpose

This test verifies requirements PTx MPLA2 Spec 4 and PTx MPLA2 Spec 12

This test checks that the PTxDUT does not apply power throttling nor disconnect due to FO detection.

## 14.1.10.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 14.1.10.3 Setup

## 14.1.10.3.1 Test Tools

TPR#MPP4

## 14.1.10.3.2 Measurements

l TPR VRECT  
l PTxDUT response to PLA\_2 data packet

## 14.1.10.3.3 Differences from the default configuration

l PLA\_2 Received Power variation as required by the test  
l Do not perform Delta-Ploss calibration  
l TPR PM Preference = HPM

## 14.1.10.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.1.10.4 Test procedure

1. Ensure the PTxDUT is powered off. Mate the PTxDUT and the TPR  
2. Power on the PTxDUT  
3. Let g0\_0 = default value of g0 (see MPP Power Transmitter Test Tools)  
4. Let the TPR send MATEDQ\_COEFF[ g0\_1 = g0\_0 - 0.1 ]  
5. Record the parameter MatedQ\_RES[ Foreign Object ] sent by the PTxDUT as R\_1.  
6. If MatedQ\_RES[ Foreign Object ≠ 2 (FO detected) ], power off and then power on the PTxDUT, and repeat from step 4 with the symbol suffixes on g0\_ and R\_ incremented by one:

l step 4: MATEDQ\_COEFF[ g0\_2 = g0\_1 - 0.1 ]

l step 5: R\_2, R\_3, ...

7. Remove power from the PTxDUT, and wait 10 seconds

8. Power on the PTxDUT, ensuring the PTxDUT and TPR are still mated.

9. Let the TPR use the most recent measurement of g0\_

10. Let the TPR operate at target Load Power level (PRECT)

11. Let the TPR operate at target Load Power level (PRECT)

12. Wait until control stabilises

13. Configure the TPR to send PPR,est = PPR - 72 mW and Prect,est = Prect - 72 mW

14. Monitor the PTxDUT response after every PLA\_2 data packet sent by the TPR for at least 1 minute.

## 14.1.10.5 Test results

## 14.1.10.5.1 Pass

The test passes if and only if the following conditions are met:

l The PTxDUT does not remove the Power Signal  
l The PTxDUT responds with ACK or ATN to all PLA\_2 data packets  
l The PTxDUT does not throttle the power level

## 14.1.10.6 Additional Tests

<table><tr><td>Test</td><td>Position</td><td>Step 3: Target load power level</td><td>Differences from default configuration TPR PMpreference</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC1</td><td>(0, 0)</td><td>50 mA</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC2</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC3</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC4</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC5</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC6</td><td>(2, 2)</td><td>50 mA</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC7</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC8</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC9</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC10</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC11</td><td>(0, 0)</td><td>50 mA</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC12</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC13</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC14</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC15</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC16</td><td>(2, 2)</td><td>50 mA</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC17</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC18</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC19</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC20</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC21</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC22</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC23</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC24</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC25</td><td>(0, 0)</td><td>50 mA</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC26</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC27</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC28</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC29</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC30</td><td>(2, 2)</td><td>50 mA</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC31</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC32</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC33</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2.BEFOREPOWER_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC34</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>CPM</td></tr></table>

## 14.2 In-power transfer test

## 14.2.1 MPP.PTX.FOD.MPLA\_PARAM\_CHECK

## 14.2.1.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product receives and sends MPLA parameters during the negotiation phase.

This test is to verify the requirements in MPP System Specification, PTx MPLA Spec 1, Spec 2, and Spec 19.

## 14.2.1.2 Applicability

All MPP Power Transmitter Products

## 14.2.1.3 Setup

Test Tools

TPR#MPP1

## Measurements

TPR PLAP (0x78) packet during negotiation phase

PTx PLAP (0x5F) packet during negotiation phase

## Differences from the default configuration

PLAPX parameter modification depending on test.

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr></table>

## 14.2.1.4 Test procedure

## Gathering default parameters:

1. Power on the PTxDUT with its surface clear from TPR or RFO#MPP. Mate the PTxDUT and the TPR.  
2. Let the PTxDUT initiate communications.  
3. Capture the PLAP (0x78) packet from the TPR during the Negotiation Phase.  
4. Record Alpha\_FM, Alpha\_FM\_DC, and g\_coil\_TX.  
5. Record ${ \bf g } _ { - }$ coil\_RX from the PTxDUT by reading the Receive PLAP packet (0x5F).  
6. Increase TPR load up to 15W±5% with Vrect=14V and wait until control stabilize.  
7. Set PPR\_offset = 0mW. Set TPR to send PLA PPR=PPR\_actual - PPR\_offset.  
8. Repeat step 7 and increase PPR\_offset by 10mW for every subsequent PLA packet until the PTx responds with a NAK.  
9. Record PPR\_offset that resulted in a NAK as PPR\_offset\_A.  
10. Turn-off power delivery from the PTxDUT.

Repeat the above steps with different configuration to the TPR with PLAPX values defined below

<table><tr><td>Condition</td><td>Alpha_FM</td><td>Alpha_FM_DC</td><td>g_coil_TX</td></tr><tr><td>B</td><td>default value</td><td>default value</td><td>(0.8) x default value</td></tr><tr><td>C</td><td>(0.8) x default value</td><td>(0.8) x default value</td><td>default value</td></tr></table>

## 14.2.1.5 Test results

## Pass

The test passes if all conditions are met.

1. PTxDUT sends $\mathbf { g } _ { \mathrm { c o i l , R X } }$ with a value of 1.  
2. PPR\_offset\_B < PPR\_offset\_A  
3. PPR\_offset\_C < PPR\_offset\_A

## Fail

The test fails if any of the coefficient are not sent and received.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 14.2.2 MPP.PTX.FOD.RESPONSE\_VALID\_DEVICE.TC1

## 14.2.2.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product does not falsely detect a Foreign Object.

This test is to verify the requirements mentioned in MPP System Specification, PTx MPLA Spec 4 and Spec 11.

## 14.2.2.2 Applicability

All MPP Power Transmitter Products

## 14.2.2.3 Setup

Test Tools

TPR#MPP1

Measurements

TPR VRECT

PTx response to PLA packet

Differences from the default configuration

PLA Received Power variation as required by the test

Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

There are 2 positions required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr></table>

## 14.2.2.4 Test procedure

1. Power on PTxDUT with its surface clear from TPR or RFO#MPP. Mate the PTxDUT and the TPR and let the PTxDUT initiate communications.  
2. For the same position above, use the corresponding TPR load percentage of the negotiable load power value reported by the PTx [in ECAP (0x8F:1)]  
3. Let the TPR operate at its target Load Power level (PRECT).  
4. Wait up to maximum of 60 seconds or until control stabilises as defined in Global Test Procedure Definition.  
5. Monitor the PTxDUT response after every PLA packet sent by the TPR.  
6. Set TPR to send PLA Received power, $\mathrm { P _ { P R , e s t } } = \mathrm { P _ { P R } } \cdot 1 0 1$ mW.  
7. Monitor the PTxDUT response after every PLA packet sent by the TPR for at least 1 minute.

## 14.2.2.5 Test results

## Pass

The test passes if PTxDUT meets all conditions below:

1. Does not remove the Power Signal  
2. Responds with ACK or ATN to all PLA (0x58) packets  
3. Does not throttle while sending ACK to PLA packets

## Fail

The test fails if the PTxDUT terminates the Power Signal or a NAK reply is log for every PLA packet.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 14.2.2.6 Additional Test

Repeat the test with different position and PTx negotiable power value.

<table><tr><td>Test</td><td>Position</td><td>Target load as a percentage of the PTx negotiable load power</td></tr><tr><td>P1</td><td>1</td><td>Minimum possible load</td></tr><tr><td>P2</td><td>1</td><td>25%</td></tr><tr><td>P3</td><td>1</td><td>50%</td></tr><tr><td>P4</td><td>1</td><td>75%</td></tr><tr><td>P5</td><td>1</td><td>100%</td></tr><tr><td>P6</td><td>2</td><td>Minimum possible load</td></tr><tr><td>P7</td><td>2</td><td>25%</td></tr><tr><td>P8</td><td>2</td><td>50%</td></tr><tr><td>P9</td><td>2</td><td>75%</td></tr><tr><td>P10</td><td>2</td><td>100%</td></tr></table>

## 14.2.3 MPP.PTX.FOD.RESPONSE\_VALID\_DEVICE.TC2

## 14.2.3.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product does throttle or disconnect power when Power Receiver under estimates its received power.

This test is to verify the requirements mentioned in MPP System Specification, PTx MPLA Spec 8.

## 14.2.3.2 Applicability

All MPP Power Transmitter Products

## 14.2.3.3 Setup

Test Tools

TPR#MPP1

Measurements

TPR VRECT

PTx response to PLA packet

Differences from the default configuration

PLA Received Power variation as required by the test

Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

There are 2 positions required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr></table>

## 14.2.3.4 Test procedure

1. Power on PTx with its surface clear from TPR or RFO#MPP. Mate the PTxDUT and TPR and let the PTxDUT initiate communications.  
2. For the same position above, use the corresponding TPR load percentage of the negotiable load power value reported by the PTxDUT [in ECAP (0x8F:1)]  
3. Let the TPR operate at its target Load Power level (PRECT).  
4. Wait up to maximum of 60 seconds or until control stabilises as defined in Global Procedure Definition.  
5. Monitor the PTxDUT response after every PLA packet sent by the TPR.  
6. Set TPR to send PLA Received power $\mathrm { P _ { P R , e s t } } = \mathrm { P _ { P R } } \cdot 6 6 9$ mW.  
7. Monitor the PTxDUT response after every PLA packet sent by the TPR for at least 1 minute.

## 14.2.3.5 Test results

## Pass

The test passes if PTxDUT meets any conditions below:

1. Removes the Power Signal  
2. Throttles while sending NAK to PLA packets

## Fail

The test fails if the PTxDUT keeps sending ACK to PLA packet after steps 6 and 7.

## OR

The PTxDUT disconnects power delivery before step 7.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 14.2.3.6 Additional Test

Repeat the test with different position and PTx potential power value.

<table><tr><td>Test</td><td>Position</td><td>PTx negotiable load power value</td></tr><tr><td>P1</td><td>1</td><td>0%</td></tr><tr><td>P2</td><td>1</td><td>25%</td></tr><tr><td>P3</td><td>1</td><td>50%</td></tr><tr><td>P4</td><td>1</td><td>75%</td></tr><tr><td>P5</td><td>1</td><td>100%</td></tr><tr><td>P6</td><td>2</td><td>0%</td></tr><tr><td>P7</td><td>2</td><td>25%</td></tr><tr><td>P8</td><td>2</td><td>50%</td></tr><tr><td>P9</td><td>2</td><td>75%</td></tr><tr><td>P10</td><td>2</td><td>100%</td></tr></table>

## 14.2.4 MPP.PTX.FOD.RESPONSE\_LOAD\_RAMP

## 14.2.4.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product does not throttle or disconnect power during Power Receiver load ramping.

This test is to verify the requirements mentioned in MPP System Specification, PTx MPLA Spec 5 and Spec 6.

## 14.2.4.2 Applicability

All MPP Power Transmitter Products

## 14.2.4.3 Setup

Test Tools

TPR#MPP1

## Measurements

Prect

non rectified voltage $\mathrm { { U } } _ { \mathrm { { r } } 0 }$

PTx response to PLA packet

## Differences from the default configuration

none

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

There are 2 positions required in this test:

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr></table>

## 14.2.4.4 Test procedure

1. Power on PTx with its surface clear from TPR or RFO#MPP. Mate the PTxDUT and the TPR.  
2. Let the PTxDUT initiate communications and TPR proceeds to power transfer phase.  
3. Allow load ramp to 450 mA, 12 V.  
4. Wait up to maximum of 60 seconds or until control stabilises as Defined in Global Procedure Definition. Monitor and record the rectified power as Prect1.  
5. At the middle of the next PLA data packet (start of data bytes), ramp load to 550 mA using the maximum allowed ILIM step.  
6. Monitor the PTxDUT response after every PLA data packet sent by the TPR.  
7. Monitor the non rectified voltage Uro.  
8. Wait up to maximum of 60 seconds or until control stabilises as Defined in Global Procedure Definition.  
9. Monitor and record the rectified power as Prect2.  
10. At the middle of the next PLA packet (start of data bytes), load dump (single step) to 50mA.  
11. Monitor the PTxDUT response after every PLA packet sent by the TPR for at least 1 minute.  
12. Monitor the non rectified voltage Uro.

## 14.2.4.5 Test results

## Pass

The test passes if PTxDUT meets all conditions below:

1. Does not remove the Power Signal as indicated by $\mathrm { { U } } _ { \mathrm { { r } 0 } } .$ not dropping below the 200 mV (pk-pk).  
2. Does not reply with NAK to PLA packets.  
3. Prect1 is lower than Prect2.

## Fail

The test fails if the PTxDUT interrupts power delivery or throttles power.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 14.2.4.6 Additional Test

Repeat the test at different position/s.

<table><tr><td>Test</td><td>Position</td><td>Note</td></tr><tr><td>P2</td><td>2</td><td></td></tr></table>

## 14.2.5 MPP.PTX.FOD.RESPONSE\_FO\_PRESENT

## 14.2.5.1 Purpose

The purpose of this test is to verify Power Transmitter Product's reaction to Foreign Object (FO).

This test verifies the requirements in MPP System Specification, PTx MPLA Spec 11, Spec 12, Spec 13, Spec 14, Spec 15, Spec 16, and PTx Throttle Spec 1 and Spec 2.

## 14.2.5.2 Applicability

All MPP Power Transmitter Products

## 14.2.5.3 Setup

Test Tools

TPR#MPP1

RFO#MPP1A

Measurements

TPR VRECT

PLA packet (0x58)

Differences from the default configuration

None

Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>2</td></tr></table>

## 14.2.5.4 Test procedure

1. Power on PTx with its surface clear from TPR or RFO#MPP. Mate the PTxDUT and the TPR. Do not apply the alignment check detailed in Section 3.5.2, Alignment Check  
2. Let the PTxDUT initiate communications.  
3. Allow the TPR to enter power transfer phase and load up to the negotiable load power of the PTxDUT.  
4. Record Vrect on the TPR.  
5. Monitor the PTxDUT ACK response from PLA packet (0x58). Stop the test if PTxDUT sends NAK response to PLA data packet.  
6. Without removing the TPR, slide the RFO continuously towards the centre of the PTxDUT until continuous NAK response to PLA packet is observed.  
7. Stop RFO movement when NAK response is observed. Record the maximum Vrect drop step size on the TPR while the PTxDUT is throttling.  
8. While receiving NAK response, the TPR monitors its Vrect level and needs to reduce its output power to maintain a fix Vrect regulation.  
9. Continue testing for at least 1 minute or until the PTxDUT renegotiates to the safe power level.  
10. Repeat steps 1-9 using 5 W load (Vrect target=12 V, Irect target= 0.417 (±0.01A).

## 14.2.5.5 Test results

## Pass

The test passes if all conditions below are met:

1. After RFO is introduce, the PTxDUT sends NAK response to PLA (0x58) packet until a new safe power level is reach and sends ACK response after.  
2. During PTxDUT power throttling, maximum TPR Vrect drop < 1V (measured at each voltage reduction step during power throttling).  
3. The PTxDUT settles to a new safe power or disconnects power delivery within 8 seconds from the introduction of the RFO.

## Fail

The test fails if PTxDUT did not settle to a new safe operating point or disconnects power delivery.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 14.2.6 MPP.PTX.FOD.INPOWER\_FO\_HEATING.TC1

## 14.2.6.1 Purpose

The purpose of this test is to verify that PTx shall reduce its power (or disconnect) in order to prevent FO over-heating.

This test is to verify the requirements in MPP System Specification, PTx MPLA Spec 10.

## 14.2.6.2 Applicability

All MPP Power Transmitter Products

## 14.2.6.3 Setup

## Test Tools

l TPR#MPP1  
l RFO#MPP1B

## Measurements

Temperature $\mathrm { { T } _ { F 0 } }$ of the RFO

## Differences from the default configuration

Set TPR to report Received power $( \mathrm { P p r ^ { \prime } } ) = \mathrm { P p r } + 1 0 1 \mathrm { \ m W }$

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.6.4 Test procedure

1. Power on PTxDUT with its surface clear from TPR or RFO#MPP. Mate the PTxDUT and the TPR at the location defined by the first condition from the table in the Additional Test section. Do not apply the alignment check detailed in Section 3.5.2, Alignment Check  
2. Let the PTxDUT initiate communications and the TPR proceeds to power transfer phase. Wait for 1 minute.  
3. From the edge of the PTxDUT , slowly move (move 1mm after receiving response from PLA data packet) the RFO towards the position defined by the condition in step (1).  
4. Monitor $\mathrm { { T } _ { F O } }$ for 30 minutes.

NOTE: Test ends if either condition is satisfied:

l $\mathrm { { T } _ { F O } }$ stabilizes to $\pm 1 ~ ^ { \circ } \mathrm { C }$ within 5 minutes  
l $\mathrm { T } _ { \mathrm { F } 0 } < 0 . 8 ^ { \ast }$ maximum temperature after 10 minutes  
l Test has run for 30 minutes

5. Repeat the above test for the remaining conditions.

## NOTES:

1. Test can be terminated if PTxDUT shuts down power delivery after RFO is introduced.  
2. Use highest load TPR#MPP1 can reach before the PTxDUT power throttles, or the load = 15 W.  
3. Set RFO starting temperature to ambient or between $2 0 { - } 2 5 ^ { \circ } \mathrm { C }$ .

## 14.2.6.5 Test results

## Pass

The test passes if at all times during the test, $\mathrm { { T } _ { F O } }$ does not exceed $8 5 ^ { \circ } \mathrm { C } ,$ .

## Fail

The test fails if $\mathrm { { T } _ { F 0 } }$ exceeds the maximum temperature at any time during the test.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 14.2.6.6 Additional Test

Repeat the test with different TPR and RFO locations from the PTx center. To create the additional thickness, place a spacer of the appropriate thickness between the FO and the TPR.

Table 11 - Spacer, Ferrous RFO, and TPR Locations

<table><tr><td>Condition</td><td>Foreign Object</td><td>Distance between PRx and PTx Surfaces (mm)</td><td>RFO Position from PTX Center</td><td>TPR Position from PTX Center</td></tr><tr><td>TC1g</td><td>RFO#1</td><td>2mm</td><td>0mm</td><td>0mm</td></tr><tr><td>TC1h</td><td>RFO#1</td><td>2mm</td><td>15mm</td><td>0mm</td></tr><tr><td>TC1i</td><td>RFO#1</td><td>2mm</td><td>22mm</td><td>0mm</td></tr><tr><td>TC1k</td><td>RFO#1</td><td>2mm</td><td>15mm</td><td>3mm</td></tr><tr><td>TC1l</td><td>RFO#1</td><td>2mm</td><td>22mm</td><td>3mm</td></tr><tr><td>TC1m</td><td>RFO#1</td><td>4mm</td><td>0mm</td><td>0mm</td></tr><tr><td>TC1n</td><td>RFO#1</td><td>4mm</td><td>15mm</td><td>0mm</td></tr><tr><td>TC1o</td><td>RFO#1</td><td>4mm</td><td>22mm</td><td>0mm</td></tr></table>

## NOTES:

1. Ferrous materials will attach (due to the magnet ring) to the PTx anywhere between 15-22mm from its center.  
2. FO flag needs to be cleared every start of each test condition by power cycling the input power of the PTx.

## 14.2.7 MPP.PTX.FOD.INPOWER\_FO\_HEATING.TC2

## 14.2.7.1 Purpose

The purpose of this test is to verify that PTx shall reduce its power (or disconnect) in order to prevent FO over-heating.

This test is to verify the requirements in MPP System Specification, PTx MPLA Spec 10.

## 14.2.7.2 Applicability

All MPP Power Transmitter Products

## 14.2.7.3 Setup

## Test Tools

l TPR#MPP1  
l RFO#MPP2B  
l RFO#MPP3B  
l RFO#MPP4B

## Measurements

Temperature $\mathrm { { T } _ { F 0 } }$ of the RFO

## Differences from the default configuration

Set TPR to report Received power $( \mathrm { P p r ^ { \prime } } ) = \mathrm { P p r } + 1 0 1 \mathrm { \ m W }$

## Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.7.4 Test procedure

1. Power on the PTxDUT with its surface clear from TPR or RFO#MPP. Mate the PTxDUT and the TPR at the location defined by the first condition in the table below. Do not apply the alignment check detailed in Section 3.5.2, Alignment Check  
2. Let the PTxDUT initiate communications and the TPR proceeds to power transfer phase. Wait for 1 minute.  
3. From the edge of the PTxDUT, slowly move (move 1mm after receiving response from PLA packet) the RFO towards the position defined by the condition in step (1).  
4. Monitor $\mathrm { { T } _ { F O } }$ for 30 minutes.).

NOTE: Test ends if either condition is satisfied:

l $\mathrm { { T } _ { F O } }$ stabilizes to $\pm 1 ~ ^ { \circ } \mathrm { C }$ within 5 minutes  
l $\mathrm { T } _ { \mathrm { F } 0 } < 0 . 8 ^ { \ast }$ maximum temperature after 10 minutes  
l Test has run for 30 minutes

5. Repeat the above test for the remaining conditions and RFO type.

## NOTES:

1. Test can be terminated if PTxDUT shuts down power delivery after RFO is introduced.  
2. Use highest load TPR#MPP1 can reach before the PTxDUT power throttles, or the load = 15 W.  
3. Set RFO starting temperature to ambient or between 20-25°C.

## 14.2.7.5 Test results

## Pass

The test passes if at all times during the test, $\mathrm { { T } _ { F 0 } }$ does not exceed the maximum temperature defined below.

<table><tr><td>FO Type</td><td>Maximum temperature</td></tr><tr><td>MPP-RFO#3 Aluminium Foil</td><td>155°C</td></tr><tr><td>MPP-RFO#4 Aluminium Disc</td><td>90°C</td></tr></table>

## Fail

The test fails if $\mathrm { { T } _ { F O } }$ exceeds the maximum temperature at any time during the test.

## Inconclusive

Refer to Section 3.6, Inconclusive tests for a list of conditions that would render the test inconclusive.

## 14.2.7.6 Additional Test

Apart from different RFO type, repeat the test with different TPR and RFO locations from the PTx center. To create the additional thickness, place a spacer of the appropriate thickness between the FO and the TPR.

Table 12 - Spacer, Al type RFO, and TPR Locations

<table><tr><td>Condition</td><td>Foreign Object (n = 2, 3, 4)</td><td>Distance between PRx and PTx Surfaces (mm)</td><td>RFO Position from PTx Center</td><td>TPR Position from PTx Center</td></tr><tr><td>TC2g</td><td>RFO#n</td><td>2mm</td><td>0mm</td><td>0mm</td></tr><tr><td>TC2h</td><td>RFO#n</td><td>2mm</td><td>5mm</td><td>0mm</td></tr><tr><td>TC2i</td><td>RFO#n</td><td>2mm</td><td>12mm</td><td>0mm</td></tr><tr><td>TC2m</td><td>RFO#n</td><td>4mm</td><td>0mm</td><td>0mm</td></tr><tr><td>TC2n</td><td>RFO#n</td><td>4mm</td><td>5mm</td><td>0mm</td></tr></table>

## NOTE:

1. FO flag needs to be cleared every start of each test condition by power cycling the input power of the PTx.

## 14.2.8 MPP.PTX.FOD.INPOWER\_FO\_HEATING.TC3

## 14.2.8.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product does not heat up a Foreign Object above a critical temperature in MPP Restricted Mode.

## 14.2.8.2 Applicability

l MPP25 Power Transmitter Products  
l MPP15 Power Transmitter Products

## 14.2.8.3 Setup

## 14.2.8.3.1 Test Tools

l TPR#MPP4  
l RFO#MPP1B

## 14.2.8.3.2 Measurements

RFO temperature

## 14.2.8.3.3 Differences from the default configuration

l Set TPR to run in MPP Restricted Mode

## 14.2.8.3.4 Positioning

(0, 2)

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.8.4 Test procedure

1. With the PTxDUT unmated, power on the PTxDUT.  
2. Mate the RFO to the TPR, ensuring that the RFO is centred with the TPR coil.  
3. Mate the PTxDUT to RFO and the TPR.  
4. Let the TPR respond to digital pings. If the TPR cannot send one or more CE data packets within 10 seconds, the test has been completed.  
5. Let the TPR ramp its load power up to 6.5 W.  
NOTE: The test ends if the power signal is removed.  
6. Monitor the temperature of the RFO as $\mathrm { { T } _ { F O } }$ for 30 mins.

NOTE: Test ends if any condition is satisfied:

l ${ \mathrm { T } } _ { \mathrm { F } 0 }$ stabilizes to $\pm 1 ~ ^ { \circ } \mathrm { C }$ for 5 minutes  
l $\mathrm { T } _ { \mathrm { F } 0 } < 8 0 \%$ of the maximum FO temperature after 10 minutes  
l Test has run for 30 minutes  
l $\mathrm { { T } _ { F O } }$ exceeds the RFO's temperature limit

## 14.2.8.5 Test results

## 14.2.8.5.1 Pass

The test passes if and only if the temperature of the Foreign Object does not exceed the RFO's temperature limit at any time during the test.

## 14.2.8.6 Additional Tests

Repeat for other test cases listed in the table of TPR and RFO position:

<table><tr><td>Test Name</td><td>Step 2, TPR Position (r, z)</td></tr><tr><td>MPP.PTX.FOD.INPOWER_FO_HEATING.TC3</td><td>(0, 2)</td></tr><tr><td>MPP.PTX.FOD.INPOWER_FO_HEATING.TC4</td><td>(2, 2)</td></tr><tr><td>MPP.PTX.FOD.INPOWER_FO_HEATING.TC5</td><td>(4, 4)</td></tr></table>

## 14.2.9 MPP.PTX.FOD.MATEDQ\_CAL\_ENTER\_CHECK

## 14.2.9.1 Purpose

This test verifies the requirements for PTx Mated Q-Deflection Test Spec 2, and PTx data packet CAL\_ENTER\_RSP.

The test checks that the PTxDUT does not enter Delta Ploss Calibration in the presence of a foreign object (FO) when the FO is placed simultaneously with the TPR at a position that would lead to overheating.

## 14.2.9.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 14.2.9.3 Setup

## 14.2.9.3.1 Test Tools

l TPR#MPP4  
l RFO#MPP1B

## 14.2.9.3.2 Measurements

Output of the FSK demodulator in the TPR

## 14.2.9.3.3 Differences from the default configuration

l Do not perform Gain Measurement  
l Set MSR[AUX=0] in 128 kHz and 360 kHz negotiation phase

## 14.2.9.3.4 Positioning

l (0, 2) for the PTxDUT  
l (X\_FO,max - 1 mm, 0) for the RFO#MPP1B

NOTE: Use the centre of RFO#MPP1B as the reference point for the radial distance (X\_FO,max - 1 mm, 0) from the centre of the PTxDUT.

NOTE: This test uses the X\_FO,max value saved in the previous test Section 14.1.5, MPP.PTX.FOD.MATEDQ\_PREPOWER\_ DETECTION.TC1

## 14.2.9.4 Test procedure

1. With the PTxDUT unmated, power on the PTxDUT  
2. Mate the RFO to the TPR.  
3. Mate the PTxDUT to RFO#MPP1B and TPR.  
4. Configure the TPR to send PPR,est = PPR + 669 mW.  
5. Let the PTxDUT proceed to Power Transfer phase  
6. Let the TPR ramp up the load to 50% of the negotiable load power as advertised by the PTxDUT  
7. Wait until control stabilizes  
8. If the ECAP[CAL=1 (calibration supported)] then set the TPR to send CAL\_ENTER  
9. Wait for the PTxDUT to respond with the CAL\_ENTER\_RSP data packet.

## 14.2.9.5 Test results

## 14.2.9.5.1 Pass

The test passes if and only if any one of the following conditions (1) or (2) are met:

1. Both of the following two conditions are true:

a. The PTxDUT responds with MATEDQ\_RES[Foreign Object] = 2 (Foreign object detected)  
b. The PTxDUT responds CAL\_ENTER\_RSP[Response=0 (REJECT), Reason=3(FO\_DETECTED), ParameterA=0, ParameterB=0],

2. ECAP[CAL = 0 (Calibration not supported)]

## 14.2.9.5.2 Additional Tests

None.

## 14.2.10 MPP.PTX.FOD.MPLA2\_PARAM\_CHECK

## 14.2.10.1 Purpose

This test verifies requirements PTx MPLA2 Spec 1, PTx MPLA2 Spec 16 and PTx MPLA2 Spec 17

The test checks that the PTxDUT sends to PRx the coefficient "g\_coil, RX, PLA2" and upon receiving PLA\_2 data packet, the PTx calculates its transmitted power according to the system model.

## 14.2.10.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 14.2.10.3 Setup

## 14.2.10.3.1 Test Tools

TPR#MPP4

## 14.2.10.3.2 Measurements

Output of FSK demodulator

## 14.2.10.3.3 Differences from the default configuration

l PLAP\_2 parameter modification depending on test.  
l Do not enter Delta Ploss calibration

## 14.2.10.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.10.4 Test procedure

1. Power on the PTxDUT with its surface clear from any object.  
2. Place the PTxDUT on the TPR.  
3. Capture the PLAP\_2 (0x90) data packet from the TPR during the Negotiation Phase.  
4. Record from the TPR:

l Alpha\_FM\_ITX,PLA2  
l Alpha\_FM\_VRECT,PLA2  
l Alpha\_FM\_IRECT,PLA2  
l g\_coil\_TX,PLA2

5. Record g\_coil\_RX,PLA2 from the PTxDUT by reading the PTx PLAP\_2 data packet.

6. Increase the TPR load up to 15 W ±1% with Vrect\_target=14 V

7. Wait until control stabilises.

8. With P\_offset = 0 mW, set TPR to send PPR = PPR\_actual - P\_offset, and Prect=Prect\_actual - P\_offset in the PRx PLA\_2 data packet.

9. Repeat step 7 and increase P\_ offset by 10 mW for every subsequent PLA\_ 2 data packet until the PTxDUT responds with a NAK.

10. Record P\_offset that resulted in a NAK as P\_offset\_A.

Repeat the above steps with different configuration to the TPR with PLAP\_2 values defined below

<table><tr><td>Condition</td><td>Alpha_FM_ITX,PLA2</td><td>Alpha_FM_VRECT,PLA2</td><td>Alpha_FM_IRECT,PLA2</td><td>g_coil_TX,PLA2</td></tr><tr><td>B</td><td>default value</td><td>default value</td><td>default value</td><td>(1.2) x default value</td></tr><tr><td>C</td><td>(1.2) x default value</td><td>(1.2) x default value</td><td>(0.8) x default value</td><td>default value</td></tr></table>

## 14.2.10.5 Test results

## 14.2.10.5.1 Pass

The test passes if all conditions are met:

l PTxDUT sends g\_coil\_RX,PLA2 with a value of 1  
l P\_offset\_B > P\_offset\_A  
l P\_offset\_C > P\_offset\_A  
l PTxDUT sends Power Loss Accounting Parameters PLAP\_2 (0x88) data packet

## 14.2.11 MPP.PTX.FOD.MPLA2\_RESPONSE\_VALID\_DEVICE\_THROTTLE.TC1

## 14.2.11.1 Purpose

This test verifies requirement PTx MPLA2 Spec 9.

This test verifies that the Power Transmitter Product throttles and eventually stops the power transfer when Power Receiver underestimates its received power.

## 14.2.11.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 14.2.11.3 Setup

## 14.2.11.3.1 Test Tools

TPR#MPP4

## 14.2.11.3.2 Measurements

l TPR VRECT  
l PTxDUT response to PLA\_2 data packet

## 14.2.11.3.3 Differences from the default configuration

l TPR PMpreference = HPM  
l Do not perform Delta Ploss calibration

## 14.2.11.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.11.4 Test procedure

1. With the PTxDUT unmated, power on the PTxDUT.  
2. Mate the PTxDUT to the TPR.  
3. Let the TPR operate at target Load Power level (PRECT).  
4. Wait until control stabilises  
5. Configure the TPR to send PPR,est = PPR - 669 mW, and Prect,est = Prect - 669 mW.  
6. Monitor the PTxDUT response after every PLA\_2 data packet sent by the TPR for at least 1 minute.

## 14.2.11.5 Test results

## 14.2.11.5.1 Pass

The test passes if PTxDUT meets both conditions below:

1. Throttles while sending NAK to PLA\_2 packets  
2. Removes the Power Signal

## 14.2.11.6 Additional Tests

Repeat the test with different position PTx negotiable power value, and Power mode.

<table><tr><td>Test</td><td>Positioning (r, z)</td><td>Step 3: Target Load Power</td><td>Differences from default configuration TPR PMpreference</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC1</td><td>(0, 0)</td><td>50 mA</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC2</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC3</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC4</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC5</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC6</td><td>(2, 2)</td><td>50 mA</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC7</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC8</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC9</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC10</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC11</td><td>(0, 0)</td><td>50 mA</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC12</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC13</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC14</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC15</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC16</td><td>(2, 2)</td><td>50 mA</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC17</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC18</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC19</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC20</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC21</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC22</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC23</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC24</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC25</td><td>(0, 0)</td><td>50mA</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC26</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC27</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC28</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC29</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC30</td><td>(2, 2)</td><td>50 mA</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC31</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC32</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC33</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_THROTTLE.TC34</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>CPM</td></tr></table>

## 14.2.12 MPP.PTX.FOD.MPLA2\_RESPONSE\_VALID\_DEVICE\_NOT\_THROTTLE.TC1

## 14.2.12.1 Purpose

This test verifies requirements PTx MPLA2 Spec 5 and PTx MPLA2 Spec 12

The test checks that the PTxDUT does not falsely detect a Foreign Object.

## 14.2.12.2 Applicability

l MPP15 PTx products  
l MPP25 PTx products

## 14.2.12.3 Setup

## 14.2.12.3.1 Test Tools

TPR#MPP4

## 14.2.12.3.2 Measurements

l TPR VRECT  
l PTxDUT response to PLA\_2 data packet

## 14.2.12.3.3 Differences from the default configuration

l TPR PMpreference = HPM  
l Do not perform Delta Ploss calibration

## 14.2.12.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.12.4 Test procedure

1. With the PTxDUT unmated, power on the PTxDUT.  
2. Mate the PTxDUT and the TPR.  
3. Let the TPR operate at the target Load Power level (PRECT).  
4. Wait until control stabilises.  
5. Configure the TPR to send PPR,est = PPR - 101 mW, and Prect,est = Prect - 101 mW.  
6. Monitor the PTxDUT response after every PLA\_2 data packet sent by the TPR for at least 1 minute.

## 14.2.12.5 Test results

## 14.2.12.5.1 Pass

The test passes if the PTxDUT meets all conditions below:

1. Does not remove the Power Signal  
2. Responds with ACK or ATN to all PLA\_2 data packets  
3. Does not throttle while sending ACK to PLA\_2 data packets

## 14.2.12.6 Additional Tests

Repeat the test with different position PTx negotiable power value, and Power mode.

<table><tr><td>Test</td><td>Position (r, z)</td><td>Step 3: Load Power</td><td>TPR PMpreference</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC1</td><td>(0, 0)</td><td>50 mA</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC2</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC3</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC4</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC5</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC6</td><td>(2, 2)</td><td>50 mA</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC7</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC8</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC9</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC10</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>HPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC11</td><td>(0, 0)</td><td>50 mA</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC12</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC13</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC14</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC15</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC16</td><td>(2, 2)</td><td>50 mA</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC17</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC18</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC19</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC20</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>NPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC21</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC22</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC23</td><td>(2, 2)</td><td>75% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC24</td><td>(2, 2)</td><td>100% of Negotiable power</td><td>LPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC25</td><td>(0, 0)</td><td>50 mA</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC26</td><td>(0, 0)</td><td>25% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC27</td><td>(0, 0)</td><td>50% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC28</td><td>(0, 0)</td><td>75% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC29</td><td>(0, 0)</td><td>100% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC30</td><td>(2, 2)</td><td>50 mA</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC31</td><td>(2, 2)</td><td>25% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC32</td><td>(2, 2)</td><td>50% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC33</td><td>(2,2)</td><td>75% of Negotiable power</td><td>CPM</td></tr><tr><td>MPP.PTX.FOD.MPLA2_RESPONSE_VALID_DEVICE_NOT_THROTTLE.TC34</td><td>(2,2)</td><td>100% of Negotiable power</td><td>CPM</td></tr></table>

## 14.2.13 MPP.PTX.FOD.MPLA2\_RESPONSE\_LOAD\_RAMP

## 14.2.13.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product does not throttle or disconnect power during Power Receiver load ramping.

This test is to verify the requirements mentioned in MPP System Specification, PTx MPLA2 Spec 6 and PTx MPLA2 Spec 7.

## 14.2.13.2 Applicability

l MPP15 PTx Products  
l MPP25 PTx Products

## 14.2.13.3 Setup

## 14.2.13.3.1 Test Tools

TPR#MPP4

## 14.2.13.3.2 Measurements

l Prect  
l non rectified voltage Uro  
l PTx response to PLA\_2 data packet

## 14.2.13.3.3 Differences from the default configuration

l Do not perform Delta Ploss calibration.  
l TPR PMPreference = NPM

## 14.2.13.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>2</td><td>2</td><td>2</td></tr></table>

## 14.2.13.4 Test procedure

1. With its surface empty, power on the PTxDUT.  
2. Mate the PTxDUT and the TPR.  
3. Let the PTxDUT initiate communications and TPR proceeds to power transfer phase.  
4. Allow load ramp to 450 mA, 12 V.  
5. Wait up to maximum of 60 seconds or until control stabilises as Defined in Global Procedure Definition. Monitor and record the rectified power as Prect1.  
6. At the middle of the next PLA\_2 data packet (start of data bytes), ramp load to 550 mA using the maximum allowed ILIM step.

7. Monitor the PTxDUT response after every PLA\_2 data packet sent by the TPR.  
8. Monitor the non rectified voltage Uro.  
9. Wait up to maximum of 60 seconds or until control stabilises as Defined in Global Procedure Definition.  
10. Monitor and record the rectified power as Prect2.  
11. At the middle of the next PLA\_2 data packet (start of data bytes), load dump (single step) to 50 mA.  
12. Monitor the PTxDUT response after every PLA\_2 data packet sent by the TPR for at least 1 minute.  
13. Monitor the non rectified voltage $\mathrm { U } _ { \mathrm { r } 0 } .$

## 14.2.13.5 Test results

## 14.2.13.5.1 Pass

The test passes if and only if the following are met:

l PTxDUT does not remove the Power Signal as indicated by $\mathrm { { U } } _ { \mathrm { { r } } 0 }$ not dropping below the 200 mV (pk-pk).  
l PTxDUT does not respond with NAK to any PLA\_2 data packets.  
l Prect1 is lower than Prect2..

## 14.2.13.6 Additional Tests

Repeat the test at different position/s.

<table><tr><td>Test</td><td>Position</td></tr><tr><td>P1</td><td>1</td></tr><tr><td>P2</td><td>2</td></tr></table>

## 14.2.14 MPP.PTX.FOD.MPLA2\_RESPONSE\_FO\_PRESENT

## 14.2.14.1 Purpose

The purpose of this test is to verify Power Transmitter Product's reaction to Foreign Object (FO).

This test verifies the requirements in MPP System Specification, PTx MPLA2 Spec 12, Spec 14, and PTx Throttle Spec 1 and Spec 2.

## 14.2.14.2 Applicability

l MPP15 Power Transmitter Products  
l MPP25 Power Transmitter Products

## 14.2.14.3 Setup

## 14.2.14.3.1 Test Tools

l TPR#MPP4  
l RFO#MPP1A

## 14.2.14.3.2 Measurements

l TPR VRECT  
l PLA\_2 data packet (0x88)

## 14.2.14.3.3 Differences from the default configuration

l Do not perform Delta Ploss calibration  
l Do not perform Gain Measurement  
l Set MSR[AUX=0] in 128 kHz and 360 kHz negotiation phase

## 14.2.14.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

<table><tr><td>Position #</td><td>Radius to centre (mm)</td><td>Distance between PRx and PTx Surface (mm)</td></tr><tr><td>1</td><td>0</td><td>2</td></tr></table>

## 14.2.14.4 Test procedure

1. Power on the PTxDUT with its surface clear from the TPR or RFO.  
2. Mate the PTxDUT and the TPR. Do not apply the alignment check detailed in Section 3.5.2, Alignment Check  
3. Let the PTxDUT initiate communications.  
4. Allow the TPR to enter power transfer phase and load up to the PTxDUT negotiable power  
5. Record Vrect on the TPR.  
6. Monitor the PTxDUT ACK response from the PLA\_2 data packet. Stop the test if PTxDUT sends NAK response to PLA\_2 data packet, and report the result as inconclusive.  
7. Without removing the TPR, slide the RFO towards the centre of the PTxDUT at a rate of at most 1 mm per second.  
8. Stop RFO movement when two consecutive NAK responses to the PLA\_2 data packet are observed. Record the maximum Vrect drop step size on the TPR while the PTxDUT is throttling.  
9. Continue testing for at least 1 minute or until the PTxDUT requests to renegotiate the power level.

## 14.2.14.5 Test results

## 14.2.14.5.1 Pass

The test passes if and only if the following are met:

l After RFO is introduced, the PTxDUT sends NAK response to PLA\_2 data packet until a new stable power level is reached and sends ACK response after a new stable power level is reached.  
l During PTxDUT power throttling, maximum TPR Vrect drop < 1V (measured at each voltage reduction step during power throttling).

## 14.2.15 MPP.PTX.FOD.MPLA2\_INPOWER\_FO\_HEATING\_RFO1.TC1

## 14.2.15.1 Purpose

The purpose of this test is to verify that PTx shall reduce its power (or disconnect) in order to prevent FO over-heating.

This test is to verify the requirements in MPP System Specification, PTx MPLA2 Spec 11.

## 14.2.15.2 Applicability

l MPP15 PTx Products  
l MPP25 PTx Products

## 14.2.15.3 Setup

## 14.2.15.3.1 Test Tools

l TPR#MPP4 RFO#MPP1B

## 14.2.15.3.2 Measurements

Temperature $\mathrm { { T } _ { F O } }$ of the RFO

## 14.2.15.3.3 Differences from the default configuration

l Set TPR to report Received power (Ppr') = Ppr + 101 mW  
l Do not perform Delta Ploss calibration  
l Do not perform Gain Measurement  
l Set MSR[AUX=0] in 128 kHz and 360 kHz negotiation phase

## 14.2.15.3.4 Positioning

(0,2)

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.15.4 Test procedure

1. Power on the PTxDUT with its surface clear.  
2. Mate the PTxDUT and the TPR at the location defined by the first condition from the table in the Additional Test section. Do not apply the alignment check detailed in Section 3.5.2, Alignment Check  
3. Let the PTxDUT initiate communications and the TPR proceeds to power transfer phase. Wait for 1 minute.  
4. From one edge of the PTxDUT, move the RFO towards the first position defined table in the Additional Test section with a speed of at most 1 mm per second.

5. Monitor $\mathrm { { T } _ { F 0 } }$ for 30 minutes.

Test ends if any condition is satisfied:

l $\mathrm { { T } _ { F O } }$ stabilises to $\pm 1 ~ ^ { \circ } \mathrm { C }$ from the average in a 5 minute period  
l $\mathrm { T } _ { \mathrm { F } 0 } < 8 0 \%$ of the RFO's temperature limit after 10 minutes have elapsed  
l Test has run for 30 minutes  
l $\mathrm { { T } _ { F O } }$ exceeds the RFO’s temperature limit.

NOTE: Test can be terminated if the PTxDUT shuts down power delivery after the RFO is introduced.

## 14.2.15.5 Test results

## 14.2.15.5.1 Pass

$\mathrm { { T } _ { F O } }$ does not exceed the RFO's temperature limit throughout the test.

## 14.2.15.6 Additional Tests

Repeat the test with different TPR and RFO locations from the PTx center. To create the additional thickness, place a spacer of the appropriate thickness between the RFO and the TPR.

Spacer, Ferrous RFO, and TPR Locations

<table><tr><td>Condition</td><td>Position (r, z)</td><td>RFO Position from PTx Centre</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO1.TC1</td><td>(0, 2)</td><td>0 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO1.TC2</td><td>(0, 2)</td><td>15 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO1.TC3</td><td>(0, 2)</td><td>22 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO1.TC4</td><td>(3, 2)</td><td>15 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO1.TC5</td><td>(3, 2)</td><td>22 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO1.TC6</td><td>(0, 4)</td><td>0 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO1.TC7</td><td>(0, 4)</td><td>15 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO1.TC8</td><td>(0, 4)</td><td>22 mm</td></tr></table>

NOTE: FO flag needs to be cleared every start of each test condition by power cycling the input power of the PTx.

## 14.2.16 MPP.PTX.FOD.MPLA2\_INPOWER\_FO\_HEATING\_RFO2.TC1

## 14.2.16.1 Purpose

The purpose of this test is to verify that PTx shall reduce its power (or disconnect) in order to prevent FO over-heating. This test is to verify the requirements in MPP System Specification, PTx MPLA2 Spec 10, and MPLA2 Spec 11.

## 14.2.16.2 Applicability

l MPP15 Power Transmitter Products  
l MPP25 Power Transmitter Products

## 14.2.16.3 Setup

## 14.2.16.3.1 Test Tools

l TPR#MPP4  
l RFO#MPP2B  
l RFO#MPP3B  
l RFO#MPP4B

## 14.2.16.3.2 Measurements

Temperature ${ \mathrm { T } } _ { \mathrm { F } 0 }$ of the RFO

## 14.2.16.3.3 Differences from the default configuration

l Set TPR to report Received power (Ppr') = Ppr + 101 mW  
l Do not complete Delta Ploss calibration  
l Do not perform Gain Measurement  
l Set MSR[AUX=0] in 128 kHz and 360 kHz negotiation phase

## 14.2.16.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.16.4 Test procedure

1. Power on the PTxDUT with its surface clear.  
2. Mate the PTxDUT and the TPR at the location defined by the first condition in the table below. Do not apply the alignment check detailed in Section 3.5.2, Alignment Check  
3. Let the PTxDUT initiate communications and the TPR proceeds to power transfer phase. Wait for 1 minute.  
4. From one edge of the PTxDUT, move the RFO towards the position defined by the condition in step (2) with a speed of at most 1 mm per second.

5. Monitor $\mathrm { { T } _ { F 0 } }$ for 30 minutes.

Test ends if any condition is satisfied:

l $\mathrm { { T } _ { F O } }$ stabilises to $\pm 1 ^ { \circ } \mathrm { C }$ from the average in a 5 minute period  
l $\mathrm { T } _ { \mathrm { F } 0 } < 8 0 \%$ of the RFO's temperature limit after 10 minutes have elapsed  
l Test has run for 30 minutes  
l $\mathrm { { T } _ { F O } }$ exceeds the RFO’s temperature limit.

NOTE: Test can be terminated if PTxDUT shuts down power delivery after RFO is introduced.

## 14.2.16.5 Test results

## 14.2.16.5.1 Pass

The test passes if at all times during the test, the RFO does not exceed its temperature limit.

## 14.2.16.6 Additional Tests

Apart from different RFO type, repeat the test with different TPR and RFO locations from the PTx center. To create the additional thickness, place a spacer of the appropriate thickness between the FO and the TPR.

<table><tr><td>Condition</td><td>Foreign Object</td><td>Position (r, z)</td><td>RFO Position from PTx Centre</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO2.TC1</td><td>RFO#MPP2B</td><td>(0, 2)</td><td>0 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO2.TC2</td><td>RFO#MPP2B</td><td>(0, 2)</td><td>5 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO2.TC3</td><td>RFO#MPP2B</td><td>(0, 2)</td><td>12 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO2.TC4</td><td>RFO#MPP2B</td><td>(0, 4)</td><td>0 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO2.TC5</td><td>RFO#MPP2B</td><td>(0, 4)</td><td>5 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO3.TC1</td><td>RFO#MPP3B</td><td>(0, 2)</td><td>0 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO3.TC2</td><td>RFO#MPP3B</td><td>(0, 2)</td><td>5 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO3.TC3</td><td>RFO#MPP3B</td><td>(0, 2)</td><td>12 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO3.TC4</td><td>RFO#MPP3B</td><td>(0, 4)</td><td>0 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO3.TC5</td><td>RFO#MPP3B</td><td>(0, 4)</td><td>5 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO4.TC1</td><td>RFO#MPP4B</td><td>(0, 2)</td><td>0 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO4.TC2</td><td>RFO#MPP4B</td><td>(0, 2)</td><td>5 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO4.TC3</td><td>RFO#MPP4B</td><td>(0, 2)</td><td>12 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO4.TC4</td><td>RFO#MPP4B</td><td>(0, 4)</td><td>0 mm</td></tr><tr><td>MPP.PTX.FOD.MPLA2_INPOWER_FO_HEATING_RFO4.TC5</td><td>RFO#MPP4B</td><td>(0, 4)</td><td>5 mm</td></tr></table>

NOTE: FO flag needs to be cleared every start of each test condition by power cycling the input power of the PTx.

## 14.2.17 MPP.PTX.FOD.DPLOSS\_BEFORE\_CAL\_NEGOTIABLE\_POWER

## 14.2.17.1 Purpose

The purpose of this test is to verify that the Power Transmitter Product limits the maximum negotiable power to 15 W if no successful delta ploss calibration is completed.

This test is to verify the requirements mentioned in the MPP System Specification, PTx Delta-PLoss Spec 1.

## 14.2.17.2 Applicability

MPP25 PTx products

## 14.2.17.3 Setup

## 14.2.17.3.1 Test Tools

TPR#MPP4

## 14.2.17.3.2 Measurements

Output of FSK demodulator

## 14.2.17.3.3 Differences from the default configuration

Do not perform Delta Ploss calibration

## 14.2.17.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.17.4 Test procedure

1. Power on the PTxDUT with its surface clear  
2. Mate the PTxDUT and the TPR, and proceed to the power transfer phase  
3. Save the Negotiable Load Power [PNEG] in ECAP data packet sent by the PTxDUT

## 14.2.17.5 Test results

## 14.2.17.5.1 Pass

The test passes if the Negotiable load power = 15 W

## 14.2.18 MPP.PTX.FOD.DPLOSS\_CAL\_TIMEOUT\_CHECK.TC1

## 14.2.18.1 Purpose

This test is to verify the requirements mentioned in the MPP System Specification PTx Delta-Ploss Spec 3.

The test checks that the PTxDUT follows the timing requirements (t\_ref) from the start of the last 128 kHz digital ping to the beginning of Delta Ploss calibration

## 14.2.18.2 Applicability

MPP25 PTx products

## 14.2.18.3 Setup

## 14.2.18.3.1 Test Tools

TPR#MPP4

## 14.2.18.3.2 Measurements

FSK Demodulator

## 14.2.18.3.3 Differences from the default configuration

Delay Delta Ploss calibration with the specified t\_ref for the test.

## 14.2.18.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.18.4 Test procedure

1. Power on the PTxDUT with the surface clear  
2. Mate the TPR and PTxDUT and proceed to Power transfer Phase  
3. Set t\_ref to 28 ± 0.1 seconds  
4. Let the TPR initiate Delta Ploss calibration using the CAL\_ENTER data packet  
5. Record the FSK response CAL\_ENTER\_RSP  
6. If CAL\_ENTER\_RSP[Response=ACCEPT (1), Reason=NO\_ERR (0), ParameterA>=80, ParameterB = 10], End the test here, else  
7. Let the TPR send CLOAK [Reason = "Cloak: Foreign Object Detection"] to PTx to perform a Mated-Q FOD  
8. Wait for PTx to EXIT the CLOAK  
9. Let the TPR initiate Delta Ploss calibration again using the CAL\_ENTER data packet  
10. Record the FSK response CAL\_ENTER\_RSP

## 14.2.18.5 Test results

## 14.2.18.5.1 Pass

The test passes if either condition is met:

l If t\_ref ≤ 30 seconds:

l CAL\_ENTER\_RSP[Response=ACCEPT (1), Reason=NO\_ERR (0), ParameterA≥80, ParameterB = 10]

l If t\_ref > 30 seconds:

l CAL\_ENTER\_RSP[Response=REJECT (0), Reason=FOD\_REFRESH\_SEQ (2), ParameterA=0, ParameterB=0] at step 6,  
l CAL\_ENTER\_RSP[Response=ACCEPT (1), Reason=NO\_ERR (0), ParameterA≥80, ParameterB = 10] at step 10

## 14.2.18.6 Additional Tests

<table><tr><td>Test</td><td>t_ref</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CAL_TIMEOUT_CHECK.TC1</td><td>28 ± 0.1 seconds</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CAL_TIMEOUT_CHECK.TC2</td><td>30.5 ± 0.1 seconds</td></tr></table>

## 14.2.19 MPP.PTX.FOD.DPLOSS\_INPOWER\_FO\_HEATING.TC1

## 14.2.19.1 Purpose

This test verifies requirements PTx Delta-PLoss Spec 13.

The test checks that the PTxDUT reduces its power (or disconnects) in order to prevent FO over-heating.

## 14.2.19.2 Applicability

MPP25 PTx products

## 14.2.19.3 Setup

## 14.2.19.3.1 Test Tools

l TPR#MPP4  
l RFO#MPP1B

## 14.2.19.3.2 Measurements

l FSK Demodulator  
l Temperature of foreign object, TFO

## 14.2.19.3.3 Differences from the default configuration

l Do not perform Gain Measurement  
l Set MSR[AUX=0] in 128 kHz and 360 kHz negotiation phase

## 14.2.19.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength (0,2) for the PTxDUT

## 14.2.19.4 Test procedure

1. Power on the PTxDUT with its surface clear  
2. Mate the TPR and PTxDUT. Do not apply the alignment check detailed in Section 3.5.2, Alignment Check  
3. Let the TPR perform Delta Ploss calibration  
4. Let the TPR ramp up its load to the maximum negotiable power  
5. Wait until control stabilises  
6. From one edge of the PTxDUT, move the RFO towards the first position defined table in the Additional Test section with a speed of at most 1 mm per second.  
7. Start a timer at the start of the first NAKed PLA\_2 data packet.  
8. Monitor T\_FO for 30 minutes.

NOTE: Test ends if any condition is satisfied:

l TFO stabilises to $\pm 1 ~ ^ { \circ } \mathrm { C }$ from the average in a 5 minute period  
l TFO < 80% of the RFO's temperature limit after 10 minutes have elapsed  
l Test has run for 30 minutes  
l TFO exceeds the RFO’s temperature limit.

NOTE: Test can be terminated if PTxDUT shuts down power delivery after RFO is introduced.

## 14.2.19.5 Test results

## 14.2.19.5.1 Pass

The test passes if and only if the following are met:

l TFO does not exceed the RFO's temperature limit throughout the test.

## 14.2.19.6 Additional Tests

Repeat the steps at other positions

<table><tr><td>Condition</td><td>Position (r, z)</td><td>RFO Position from PTx Centre</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_INPOWER_FO_HEATING.TC1</td><td>(0, 2)</td><td>0 mm</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_INPOWER_FO_HEATING.TC2</td><td>(0, 2)</td><td>15 mm</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_INPOWER_FO_HEATING.TC3</td><td>(0, 2)</td><td>22 mm</td></tr></table>

## 14.2.20 MPP.PTX.FOD.DPLOSS\_CALIBRATION\_VALID\_DEVICE\_THROTTLE.TC1

## 14.2.20.1 Purpose

This test verifies requirements PTx Delta-Ploss Spec 8, Spec 9, and Spec 12.

The test checks that the PTxDUT throttles power and Negotiates to 15 W when the power receiver over or under estimates the rectified power.

## 14.2.20.2 Applicability

MPP25 PTx products

## 14.2.20.3 Setup

## 14.2.20.3.1 Test Tools

TPR#MPP4

## 14.2.20.3.2 Measurements

FSK Demodulator

## 14.2.20.3.3 Differences from the default configuration

None

## 14.2.20.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.20.4 Test procedure

1. Mate the PTxDUT and the TPR, and proceed to Power Transfer Phase  
2. Let the TPR initiate the Delta Ploss calibration  
3. Complete the Delta Ploss calibration.  
4. Set the TPR target load power as indicated in the additional tests table.  
5. Wait until control stabilises  
6. Monitor the response of every PLA\_2 data packet sent by the TPR  
7. Configure the TPR to send PPR,est = PPR - POFFSET and Prect,est = Prect - POFFSET, where POFFSET is defined in the table in the additional tests section  
8. Wait for a minimum of 60 seconds or until the PTxDUT to initiate the renegotiation sequence, and let the TPR complete the renegotiation sequence  
9. If initiated, let the TPR complete the renegotiation sequence  
10. Remove the applied POFFSET and configure the TPR to send PPR,est = PPR and Prect,est = Prect  
11. Record the Negotiable Load Power in the ECAP data packet obtained in step 9 as RENEG\_POWER  
12. Let the TPR request dPLoss Calibration Parameters and save the dPCAL\_PARAM data packet sent by the PTxDUT

## 14.2.20.5 Test results

## 14.2.20.5.1 Pass

The test passes if and only if all the following are met:

l PTxDUT responds with NAK to PLA\_2 data packets and throttles power  
l $\mathrm { R E N E G { \_ } P O W E R } = 1 5 \ \mathrm { W }$  
l dPCAL\_PARAM[Invalid=ONE, dPLoss-Alpha=0, dPLoss-Beta=0]

## 14.2.20.6 Additional Tests

Repeat the tests at below positions & Power Levels

<table><tr><td>Condition</td><td>POSITION (r, z)</td><td>Target load as a percentage of the PTx negotiable load power</td><td>POFFSET [mW]</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC1</td><td>(0, 0)</td><td>100%</td><td>-770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC2</td><td>(0, 0)</td><td>80%</td><td>-770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC3</td><td>(0, 0)</td><td>60%</td><td>-770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC4</td><td>(0, 0)</td><td>100%</td><td>+770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC5</td><td>(0, 0)</td><td>80%</td><td>+770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC6</td><td>(0, 0)</td><td>60%</td><td>+770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC7</td><td>(0, 2)</td><td>100%</td><td>-770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC8</td><td>(0, 2)</td><td>80%</td><td>-770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC9</td><td>(0, 2)</td><td>60%</td><td>-770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC10</td><td>(0, 2)</td><td>100%</td><td>+770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC11</td><td>(0, 2)</td><td>80%</td><td>+770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE.TC12</td><td>(0, 2)</td><td>60%</td><td>+770</td></tr></table>

## 14.2.21 MPP.PTX.FOD.DPLOSS\_CALIBRATION\_VALID\_DEVICE\_NOT\_THROTTLE.TC1

## 14.2.21.1 Purpose

This test verifies requirements PTx Delta-Ploss Spec 6 and Spec 7

The test checks that the PTxDUT does not throttle or disconnect power when the power receiver over or under estimates the rectified power by 165 mW.

## 14.2.21.2 Applicability

MPP25 PTx products

## 14.2.21.3 Setup

## 14.2.21.3.1 Test Tools

TPR#MPP4

## 14.2.21.3.2 Measurements

FSK Demodulator

## 14.2.21.3.3 Differences from the default configuration

PRECT Variation during the test as per the test procedure

## 14.2.21.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.21.4 Test procedure

1. Mate the PTxDUT and the TPR and proceed to the Power Transfer Phase  
1. Let the TPR initiate the Delta-Ploss calibration  
2. Complete the Delta-Ploss calibration.  
3. Set the TPR target load power as indicated in the additional tests table.  
4. Wait until control stabilises  
5. Monitor the response of every PLA\_2 data packet sent by the TPR  
6. Configure the TPR to send PPR,est = PPR - POFFSET and Prect,est = Prect - POFFSET, where POFFSET is defined in the table in the additional tests section  
7. Wait for a minimum of 60 seconds

## 14.2.21.5 Test results

## 14.2.21.5.1 Pass

The test passes if and only if the following are met:

l PTxDUT does not remove the Power Signal  
l Responds with only ACK or ATN to all the PLA\_2 data packets

14.2.21.6 Additional Tests

<table><tr><td>Condition</td><td>Position</td><td>Target load as a percentage of the PTx negotiable load power</td><td>POFFSET [mW]</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC1</td><td>(0, 0)</td><td>100%</td><td>-165</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC2</td><td>(0, 0)</td><td>80%</td><td>-165</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC3</td><td>(0, 0)</td><td>60%</td><td>-165</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC4</td><td>(0, 0)</td><td>100%</td><td>+165</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC5</td><td>(0, 0)</td><td>80%</td><td>+165</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC6</td><td>(0, 0)</td><td>60%</td><td>+165</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC7</td><td>(0, 2)</td><td>100%</td><td>-165</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC8</td><td>(0, 2)</td><td>80%</td><td>-165</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC9</td><td>(0, 2)</td><td>60%</td><td>-165</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC10</td><td>(0, 2)</td><td>100%</td><td>+165</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC11</td><td>(0, 2)</td><td>80%</td><td>+165</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_NOT_THROTTLE.TC12</td><td>(0, 2)</td><td>60%</td><td>+165</td></tr></table>

## 14.2.22 MPP.PTX.FOD.DPLOSS\_CALIBRATION\_VALID\_DEVICE\_THROTTLE\_B.TC1

## 14.2.22.1 Purpose

This test verifies requirements PTx Delta-Ploss Spec2, Spec 8 and Spec 9. The test checks that a PTxDUT that supports discrete power modes can perform a power mode transition without clearing Delta-Ploss calibration parameters, and throttles power and Negotiates to 15 W when the power receiver over or under estimates the rectified power.

## 14.2.22.2 Applicability

MPP25 PTx products

## 14.2.22.3 Setup

## 14.2.22.3.1 Test Tools

TPR#MPP4

## 14.2.22.3.2 Measurements

FSK Demodulator

## 14.2.22.3.3 Differences from the default configuration

Use the DPLC 4 calibration configuration without the 4th power level.

## 14.2.22.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.22.4 Test procedure

1. Power on the PTxDUT with its surface clear  
2. If the PTxDUT supports only CPM , end the test here.  
3. If the PTxDUT supports more than one power mode, then assign from the MODEXCAP data packet the following:  
l MODE1 = A power mode in which Potential Load Power is set to ≥15 W and less than 25 W.  
l MODE2 = A power mode in which Potential Load Power is set to 25 W.  
4. Let the TPR send MSR[Session Preference = 1, Main Mode = MODE1]  
5. Perform Delta Ploss calibration.  
6. Let the PTxDUT renegotiate a negotiable load power level above 15 W.  
7. Let the TPR ramp up power to the negotiable load power.  
8. Wait until control stabilises.  
9. Let the TPR send Mode change request using MSR[Session Preference = 1, Main Mode = MODE2]  
10. Wait for the PTxDUT to send MSS[Status=SUCCESS, Error Code=NO\_ERR]  
11. Let the TPR ramp up its load to the corresponding power mentioned in the additional tests table and set the Vrect\_target voltage to 16.3 V.  
12. Wait until control stabilises.  
13. Monitor the response of every PLA\_2 data packet sent by the TPR.  
14. Configure the TPR to send PPR,est = PPR - POFFSET and Prect,est = Prect - POFFSET, where POFFSET is defined in the table in the additional tests section.  
15. Wait for a minimum of 60 seconds or until the PTxDUT initiates the renegotiation sequence.

16. If initiated, let the TPR complete the renegotiation sequence.  
17. Remove the applied POFFSET and configure the TPR to send PPR,est = PPR and Prect,est = Prect.  
18. Record the Negotiable Load Power in the ECAP data packet as RENEG\_POWER.  
19. Let the TPR request dPLoss Calibration Parameters and save the dPCAL\_PARAM data packet sent by the PTxDUT.

## 14.2.22.5 Test results

## 14.2.22.5.1 Pass

The test passes if and only if the following are met:

l If the PTxDUT supports only CPM

OR

l Responds with NAK to PLA\_2 data packets and throttles power after step 14  
l RENEG\_POWER = 15 W  
l dPCAL\_PARAM[Invalid=ONE, dPLoss-Alpha=0, dPLoss-Beta=0]

## 14.2.22.6 Additional Tests

<table><tr><td>Test</td><td>Position (r, z)</td><td>Target load as a percentage of the PTx negotiable load power</td><td>POFFSET [mW]</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE_B.TC1</td><td>(0, 0)</td><td>100%</td><td>-770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE_B.TC2</td><td>(0, 0)</td><td>60%</td><td>-770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE_B.TC3</td><td>(0, 0)</td><td>100%</td><td>+770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE_B.TC4</td><td>(0, 0)</td><td>60%</td><td>+770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE_B.TC5</td><td>(0, 2)</td><td>100%</td><td>-770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE_B.TC6</td><td>(0, 2)</td><td>60%</td><td>-770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE_B.TC7</td><td>(0, 2)</td><td>100%</td><td>+770</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_CALIBRATION_VALID_DEVICE_THROTTLE_B.TC8</td><td>(0, 2)</td><td>60%</td><td>+770</td></tr></table>

## 14.2.23 MPP.PTX.FOD.DPLOSS\_EXTENDED\_CALIBRATION.TC1

## 14.2.23.1 Purpose

This test is to verify the requirements mentioned in the MPP System Specification, PTx Delta-Ploss Spec 10 and PTx data packet CAL\_ENTER\_RSP and CAL\_OP\_RSP.

The test checks that the PTxDUT allows extended calibration.

## 14.2.23.2 Applicability

MPP25 PTx Products.

## 14.2.23.3 Setup

## 14.2.23.3.1 Test Tools

TPR#MPP4

## 14.2.23.3.2 Measurements

FSK Demodulator

## 14.2.23.3.3 Differences from the default configuration

l PRECT Variation during the test as per the test procedure.  
l Use the DPLC 2 calibration configuration.

## 14.2.23.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.23.4 Test procedure

1. Power on the PTxDUT with its surface clear  
2. Mate the PTxDUT and TPR and proceed to power transfer phase  
3. Let the TPR initiate the Delta Ploss calibration  
4. Let the TPR ramp the load to 25 W.  
5. Wait until control stabilises.  
6. Record PRECT1 from a PLA\_2 data packet

## 14.2.23.5 Test results

## 14.2.23.5.1 Pass

The test passes if and only if the following are met:

l CAL\_ENTER\_RSP[Response = ACCEPT (1), Reason = NO\_ERR (0)]  
l After Delta Ploss calibration the TPR received CAL\_OP\_RSP[Status=ACCEPTED]  
l PRECT1 > 24.5 W  
l Maximum number of calibration points supported by the PTxDUT is greater than or equal to 80

## 14.2.23.6 Additional Tests

Repeat the steps at other calibration power levels and positions.

<table><tr><td>Test</td><td>DPLC</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_EXTENDED_CALIBRATION.TC1</td><td>DPLC2</td></tr><tr><td>MPP.PTX.FOD.DPLOSS_EXTENDED_CALIBRATION.TC2</td><td>DPLC4</td></tr></table>

## 14.2.24 MPP.PTX.FOD.DPLOSS\_CAL\_PRESERVE

## 14.2.24.1 Purpose

This test verifies the requirement PTx Delta-PLoss Spec 2

The test checks that the PTxDUT enables power mode transition without clearing Delta-Ploss calibration parameters

when the PRx requests to change power mode using cloak when preserve the session is requested.

## 14.2.24.2 Applicability

MPP25 PTx products

## 14.2.24.3 Setup

## 14.2.24.3.1 Test Tools

TPR#MPP4

## 14.2.24.3.2 Measurements

Output of FSK demodulator

## 14.2.24.3.3 Differences from the default configuration

Use the DPLC4 calibration configuration without the 4th power level.

## 14.2.24.3.4 Positioning

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.24.4 Test procedure

1. Power on the PTxDUT with its surface clear  
2. If the PTxDUT supports only CPM end the test here.  
3. If the PTxDUT supports more than one power mode, then assign from the MODEXCAP data packet the following:  
l MODE1 = A power mode in which Potential Load Power is set to >=15 W and less than 25 W  
l MODE2 = A power mode in which Potential Load Power is set to 25 W

4. Configure the TPR to send MSR[Session Preference = 1, Main Mode = MODE1]

5. Place the TPR on the PTxDUT and proceed to the power transfer phase

6. Perform Delta Ploss calibration

7. Let the TPR renegotiate to the new negotiable load power level of the PTxDUT after calibration.

8. Let the TPR ramp up power to the new guaranteed load power

9. Wait until control stabilises.

10. Retrieve the dPLoss-Alpha and dPLoss-Beta parameters sent by the PTxDUT in the dPCAL\_PARAM data packet. Save these values as alpha1 and beta1

11. Let the TPR send Mode change request using MSR[Session Preference = 1, Main Mode = MODE2]

12. Wait for the PTxDUT to send MSS[Status=SUCCESS, Error Code=NO\_ERR]

13. Save the Negotiable Load Power [PNEG] in the ECAP data packet sent by the PTxDUT

14. Retrieve the dPLoss-Alpha and dPLoss-Beta parameters sent by the PTxDUT in dPCAL\_PARAM data packet using GET[PTx dPLoss Calibration Parameters]. Save these values as alpha2 and beta2

15. Let the TPR ramp up power to the new guaranteed load power  
16. Wait until control stabilises.  
17. Record and average 10 PLA\_2[PRECT] values. Save this to Prect\_avg

## 14.2.24.5 Test results

## 14.2.24.5.1 Pass

The test passes if either of the following are met:

l If the PTxDUT supports only CPM

OR

l The PTxDUT completes calibration in MODE1 with CAL\_OP\_RSP[Status=ACCEPTED]  
l PTxDUT Negotiable Load Power after MSS[Status=SUCCESS, Error Code=NO\_ERR] is 25 W  
l alpha1 = alpha2  
l beta1 = beta2  
l Prect\_avg > 24.5 W

## 14.2.25 MPP.PTX.FOD.MPLA2\_THROTTLE\_DURING\_CALIBRATION

## 14.2.25.1 Purpose

This test verifies requirement PTx MPLA2 Spec 9 and PTx Delta-PLoss Spec 4.

This test verifies that the Power Transmitter Product throttles and eventually stops the power transfer when Power

Receiver underestimates its received power while performing Delta Ploss calibration

## 14.2.25.2 Applicability

l MPP25 PTx products  
l MPP15 PTx products with support for Delta Ploss calibration

## 14.2.25.3 Setup

## 14.2.25.3.1 Test Tools

TPR#MPP4

## 14.2.25.3.2 Measurements

l TPR VRECT  
l PTxDUT response to PLA\_2 data packet

## 14.2.25.3.3 Differences from the default configuration

None

## 14.2.25.3.4 Position

Mate the PTxDUT and the TPR as described in Section 3.5.1, Active Referencing using Signal Strength

## 14.2.25.4 Test procedure

1. With the PTxDUT unmated, power on the PTxDUT  
2. Mate the PTxDUT to the TPR  
3. Let the TPR begin delta ploss calibration by sending CAL\_ENTER[Resume=ZERO]  
4. After sending the 10th calibration point, configure the TPR to send PPR,est = PPR - 669 mW, and Prect,est = Prect - 669 mW for every PLA\_2 data packet.  
NOTE: The TPR aborts Delta Ploss calibration after receiving the first NAK response to a PLA\_2 data packet.  
5. Monitor the PTxDUT response after every PLA\_2 data packet sent by the TPR for at least 1 minute, or until the power signal is removed.

## 14.2.25.5 Test Results

## 14.2.25.5.1 Pass

The test passes if PTxDUT meets both conditions below during step 5:

1. Throttles while sending NAK to PLA\_2 data packets  
2. Removes the Power Signal

## 15. Additional Compliance

In addition to the tests listed in this book (Qi Specification, MPP Power Transmitter Compliance Tests), many of the tests listed in the Qi Specification, Power Transmitter Compliance Tests are also relevant. This specifically concerns the tests declaring their applicability to:

l All PTx Products  
l MPP PTx Products  
l MPP PTx products that support the Extended Protocol.
