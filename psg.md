## Description
Make some waveform.
## Usage
`psg(wftype[, vol[, freq[, duty[, phase]]]])`
## Parameters
| Name | Type | Description |
| ---- | ---- | ---- |
| `wftype` | `selection` | type of waveform. (see later) |
| `vol` | `float` | volume of waveform.(optional) |
| `freq` | `float` | frequency of waveform.(optional) |
| `duty` | `integer` | duty of square wave.(square wave only, optional) |
| `phase` | `integer` | phase of waveform.(optional) |
## Selections
| Name | Description |
| ---- | ---- |
| `wft.SQU` | square wave |
| `wft.TRI` | triangle wave |
| `wft.SAW` | sawtooth wave |
| `wft.SIN` | sine wave |
| `wft.NOI` | noise wave |