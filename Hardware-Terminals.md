# Implementing a New EtherCAT Device

To add a new hardware terminal (such as a digital input/output module or specialized sensor) to the library, you need to define its data structures, map its Process Data Objects (PDOs), and implement the required abstraction traits.

Using the Beckhoff EL1002 (2-Channel Digital Input) as an example, this guide walks through the standard implementation pattern.
Step 1: Define the Device Struct & Macros

Every device requires a main struct that holds its mapped PDO data and internal tracking state (like is_used). Derive EthercatDevice using the procedural macro to hook it into the master abstraction layer.
Rust

#[derive(Clone, EthercatDevice)]
pub struct EL1002 {
    pub txpdo: EL1002TxPdo,
    is_used: bool,
}

// Implement base processing and formatting traits
impl EthercatDeviceProcessing for EL1002 {}

impl std::fmt::Debug for EL1002 {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "EL1002")
    }
}

impl NewEthercatDevice for EL1002 {
    fn new() -> Self {
        Self {
            txpdo: EL1002TxPdo::default(),
            is_used: false,
        }
    }
}

Step 2: Map the Process Data Objects (PDOs)

Define the TX or RX PDO structs using the TxPdo derive macro. Use #[pdo_object_index(...)] attributes to map fields directly to their corresponding Object Dictionary indexes (e.g., 0x1A00 for channel 1).
Rust

#[derive(Debug, Clone, TxPdo)]
pub struct EL1002TxPdo {
    #[pdo_object_index(0x1A00)]
    pub channel1: Option<BoolPdoObject>,
    #[pdo_object_index(0x1A01)]
    pub channel2: Option<BoolPdoObject>,
}

impl Default for EL1002TxPdo {
    fn default() -> Self {
        Self {
            channel1: Some(BoolPdoObject::default()),
            channel2: Some(BoolPdoObject::default()),
        }
    }
}

Step 3: Implement Terminal-Specific Traits (e.g., DigitalInputDevice)

Because the library decouples hardware from hardcoded master code, you implement specific interface traits (like DigitalInputDevice) so your machine logic can interact with the buffers generically.
Rust

impl DigitalInputDevice for EL1002 {
    fn get_input(&self, port: usize) -> Result<bool, anyhow::Error> {
        let error = anyhow::anyhow!(
            "[{}::Device::digital_input_state] Port index {} is not available",
            module_path!(),
            port
        );

        match port {
            0 => Ok(self.txpdo.channel1.as_ref().ok_or(error)?.value),
            1 => Ok(self.txpdo.channel2.as_ref().ok_or(error)?.value),
            _ => Err(anyhow::anyhow!(
                "EL1002 has 2 ports (0-1), requested index {}",
                port
            )),
        }
    }

    fn get_port_count(&self) -> usize {
        2
    }
}

Step 4: Define Port Mappings & Predefined Assignments

To make referencing ports clean in user machine logic, provide a port enum and a predefined PDO configuration assignment handler.
Rust

#[derive(Debug, Clone, Copy)]
pub enum EL1002Port {
    DI1,
    DI2,
}

impl EL1002Port {
    pub const fn to_bit_index(&self) -> usize {
        match self {
            Self::DI1 => 0,
            Self::DI2 => 1,
        }
    }
}

#[derive(Debug, Clone)]
pub enum EL1002PredefinedPdoAssignment {
    All,
}

impl PredefinedPdoAssignment<EL1002TxPdo, ()> for EL1002PredefinedPdoAssignment {
    fn txpdo_assignment(&self) -> EL1002TxPdo {
        match self {
            Self::All => EL1002TxPdo {
                channel1: Some(BoolPdoObject::default()),
                channel2: Some(BoolPdoObject::default()),
            },
        }
    }

    fn rxpdo_assignment(&self) {
        unreachable!() // Input-only device has no RX PDOs
    }
}

Step 5: Specify Device Identity Constants

Finally, export the hardware identity tuple (Vendor ID, Product ID, and Revision) so the master can automatically recognize and bind the physical terminal during bus scanning.
Rust

pub const EL1002_VENDOR_ID: u32 = 0x2;
pub const EL1002_PRODUCT_ID: u32 = 65679442;
pub const EL1002_REVISION_A: u32 = 1179648;

pub const EL1002_IDENTITY_A: SubDeviceIdentityTuple =
    (EL1002_VENDOR_ID, EL1002_PRODUCT_ID, EL1002_REVISION_A);

Checklist for New Devices:

    [ ] Implement NewEthercatDevice & EthercatDeviceProcessing

    [ ] Define TxPdo/RxPdo structs with correct #[pdo_object_index] attributes

    [ ] Implement the corresponding functional trait (e.g., DigitalInputDevice, AnalogInputDevice, etc.)

    [ ] Define Vendor, Product, and Revision constants for bus identification