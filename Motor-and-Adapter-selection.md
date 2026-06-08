### DC Geared Motor Selection

The segregation mechanism consists of a lightweight plastic cylindrical separator, stainless steel mesh, aluminium support rods, and the waste material being processed.

#### Load Estimation

| Component | Mass (kg) |
|------------|------------|
| Plastic Cylindrical Separator | 0.15 |
| Stainless Steel Mesh | 0.05 |
| Aluminium Support Structure | 0.12 |
| Shaft and Coupling | 0.08 |
| Maximum Waste Load | 0.50 |
| **Total Load** | **0.90 kg** |

Weight acting on the mechanism:

W = m × g

W = 0.90 × 9.81

W = 8.83 N

Assuming an effective drum radius of:

r = 0.11 m

Required torque:

T = W × r

T = 8.83 × 0.11

T = 0.913 Nm

Including a Factor of Safety (FOS) of 1.5:

Tdesign = 0.913 × 1.5

Tdesign = 1.3695 Nm

A standard 12V 200 RPM DC geared motor typically provides 1–2 Nm torque, which is the required range design torque.

Therefore, a 12V 200 RPM DC geared motor was selected for rotating the segregation mechanism.

### Servo Motor Selection

The gate mechanism is actuated using a micro servo motor. The gate is fabricated from lightweight acrylic/plastic material and therefore requires only a small amount of torque for operation.

#### Load Estimation

| Component | Mass (kg) |
|------------|------------|
| Gate Plate | 0.02 |
| Fasteners and Linkage | 0.01 |
| Total Moving Mass | 0.03 |

Weight acting on the gate:

W = m × g

W = 0.03 × 9.81

W = 0.294 N

Distance of gate center from pivot:

r = 0.04 m

Required Torque:

T = W × r

T = 0.294 × 0.04

T = 0.0118 N-m

Including a Factor of Safety (FOS) of 2:

Tdesign = 0.0118 × 2

Tdesign = 0.0236 N-m

Converting to kg-cm:

Tdesign ≈ 0.24 kg-cm

The SG90 micro servo motor provides approximately 1.8 kg-cm torque, which is significantly greater than the required torque.

Therefore, the SG90 servo motor was selected for operating the waste-diversion gate.

| Parameter | Value |
|------------|---------|
| Servo Type | SG90 Micro Servo |
| Operating Voltage | 4.8–6 V |
| Rated Torque | 1.8 kg-cm |
| Rotation Range | 180° |
| Application | Gate Control |

## 7.2 Adapter Selection

The system consists of:

| Component | Voltage | Current |
|------------|----------|----------|
| 200 RPM DC Geared Motor | 12 V | 0.8 A |
| SG90 Servo Motor | 5 V | 0.25 A |
| Arduino Uno | 5 V | 0.05 A |

Total current requirement:

Itotal = 0.8 + 0.25 + 0.05

Itotal = 1.10 A

Including a safety factor of 1.5:

Idesign = 1.10 × 1.5

Idesign = 1.65 A

Therefore, a standard **12V, 2A DC adapter** was selected to provide sufficient power for the DC motor, servo motor, and Arduino controller.

### Selected Adapter

| Parameter | Value |
|------------|---------|
| Adapter Type | DC Power Adapter |
| Output Voltage | 12 V |
| Output Current | 2 A |
| Output Power | 24 W |
| Application | Complete System Power Supply |

Therefore, a 12V–2A adapter was selected because it satisfies the voltage and current requirements of the entire waste segregation system while providing adequate safety margin.