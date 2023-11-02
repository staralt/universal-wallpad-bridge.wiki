## Ventilator

#### Topics ( HyundaiHT ):

- ventilator/
    - power: bool
        - /set: bool
    - mode: (String) [VentilatorMode](#string-ventilatormode) \[Fully\]
        - /set: [VentilatorMode](#string-ventilatormode) \[Fully\]
    - fan_speed: (uint) [VentilatorFanSpeed](#string-ventilatormode) \[Fully\]
        - /set: [VentilatorFanSpeed](#string-ventilatormode) \[Fully\]
    - timer/status: bool
        - Read Only

#### Optional:

- ventilator/
    - ``timer/status == true`` timer: (uint) Duration (in minutes)
        - /set: (uint) Duration (in minutes)
    - ``timer/status == true`` timer/remaining: (uint) Duration (in minutes) 
        - Read Only
        
<br>
<hr>

#### ``string`` VentilatorMode:

- Off
- Normal
- Passthrough

#### ``uint | string`` VentilatorFanSpeed:

- Low = 1
- Medium = 2
- High = 3

