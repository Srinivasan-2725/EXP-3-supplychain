# EXPERIMENT-3 SUPPLY CHAIN TRANSPARENCY

# Aim:
To develop a smart contract that tracks the supply chain of luxury goods, ensuring authenticity.

# Algorithm:
The manufacturer records product creation details on-chain.

The product moves through different supply chain checkpoints.

The ownership of the product can be transferred securely.

Buyers can verify the product’s authenticity.

# Program:

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract LuxurySupplyChain {
    struct Product {
        string name;
        address currentOwner;
        bool verified;
    }

    mapping(uint256 => Product) public products;

    event ProductRegistered(uint256 productId, string name);
    event OwnershipTransferred(uint256 productId, address newOwner);

    function registerProduct(uint256 productId, string memory name) public {
        require(products[productId].currentOwner == address(0), "Product already registered");
        products[productId] = Product(name, msg.sender, true);
        emit ProductRegistered(productId, name);
    }

    function transferOwnership(uint256 productId, address newOwner) public {
        require(products[productId].currentOwner == msg.sender, "Not the owner");
        products[productId].currentOwner = newOwner;
        emit OwnershipTransferred(productId, newOwner);
    }

    function verifyProduct(uint256 productId) public view returns (string memory, address, bool) {
        Product memory p = products[productId];
        return (p.name, p.currentOwner, p.verified);
    }
}

```
# Expected Output:
A luxury good (e.g., a Rolex watch) is registered on-chain.

Ownership is transferred at every checkpoint.

Buyers can check the authenticity before purchasing.

High-Level Overview:
Helps prevent counterfeit luxury goods.

Teaches real-world supply chain use cases.

# RESULT :

<img width="1447" height="905" alt="Screenshot 2026-11-23 142747" src="https://github.com/user-attachments/assets/b54bafed-ff54-4bd6-85fd-501f6ec4209b" />
<img width="1920" height="1080" alt="Screenshot 2026-11-23 142717" src="https://github.com/user-attachments/assets/51988f55-8a58-4380-a2ef-ebd342a52b6c" />

