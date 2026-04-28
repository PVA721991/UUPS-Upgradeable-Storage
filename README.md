# UUPS-Upgradeable-Storage
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts-upgradeable/proxy/utils/UUPSUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol";

contract StorageUUPS is Initializable, UUPSUpgradeable, OwnableUpgradeable {
    uint256 public value;

    error UnauthorizedUpgrade();

    event ValueChanged(uint256 oldValue, uint256 newValue);

    function initialize(address initialOwner) public initializer {
        __Ownable_init(initialOwner);
    }

    function setValue(uint256 _newValue) public onlyOwner {
        uint256 oldValue = value;
        value = _newValue;
        emit ValueChanged(oldValue, _newValue);
    }

    function _authorizeUpgrade(address newImplementation) internal override onlyOwner {
        // Add additional checks if needed
    }
}
