# SimpleETHTracker.sol
Remix - Deploy Contract On Base Network SimpleETHTracker.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleETHTracker {
    mapping(address => uint) public deposits;

    function deposit() public payable {
        deposits[msg.sender] += msg.value;
    }
}
