🧩 Overview

The SimpleStorage contract allows users to:

Store a single unsigned integer (uint256) on the blockchain.

Retrieve the stored number at any time.

This example is great for beginners who want to understand how state variables and basic functions work in Solidity.

💻 Code
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimpleStorage {
    uint256 private number;

    // Function to store a number
    function store(uint256 _number) public {
        number = _number;
    }

    // Function to retrieve the stored number
    function retrieve() public view returns (uint256) {
        return number;
    }
}

⚙️ How It Works

Deploy the Contract

Compile and deploy using Remix IDE
.

Select Solidity compiler version ^0.8.0.

Store a Number

Call the store(uint256 _number) function.

Example: Input 42 → The number 42 is saved to the blockchain.

Retrieve the Number

Call the retrieve() function.

Returns the last stored number.

🧠 Concepts Covered

State variables

Public and private visibility

view function (read-only)

Basic contract interaction

🪙 License

This project is licensed under the MIT License — feel free to use, modify, and share it.
