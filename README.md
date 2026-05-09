// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract StakzToken is ERC20 {
    constructor() ERC20("Stakz Token", "STAKZ") {
        _mint(msg.sender, 21_000_000 * 10**18);
    }
}
