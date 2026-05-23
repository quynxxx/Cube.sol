# Cube.sol
Cube.sol
pragma solidity ^0.8.20;
contract Cube {
    function cube(uint x) public pure returns(uint) {
        return x * x * x;
    }
}
