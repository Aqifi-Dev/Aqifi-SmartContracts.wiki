## Sandbox Smart Contracts !
1) Sandbox is using 3 types of ERC smart contracts for Development: ERC20, ERC1155, ERC721. Templates for each involved with the creation of digital assets/NFT's are listed below
* 1.1) ERC721: For in game Assets/Land. Provides ability to get accounts current token balance, supply of tokens, specific token owner information, NFT transactions are enabled from one account to another.

```Solidity
//NFT Token contract ERC721 for characters/Land
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0; // <-- version directive

// imports
// contracts from open zeppelin, audited smart contract library. 
import "@openzeppelin/contracts/token/ERC721/extensions/ERC721URIStorage.sol";
import "@openzeppelin/contracts/utils/math/SafeMath.sol";
import "@openzeppelin/contracts/utils/Counters.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

// ERC721URIStorage is an implementation of the token standards, useful for storage of character data
// ownable is regarding permissions around the tokens and who they belong to. 
contract Character is ERC721URIStorage, Ownable {
  using Counters for Counters.Counter;
  using SafeMath for uint256;

  Counters.Counter private _tokenIds;

  // these are all optional params we might create for our characters
  uint256 fee = 0.00 ether; // <-- any fees we want to change on txs
  uint256 public constant maxSupply = 10000; // <-- max supply of tokens
  uint256 public maxMintAmountPerTx = 1; // <-- max mints per tx
  uint256 public perAddressLimit = 100; // <-- max
  string public notRevealedUri = "ipfs://INSERT_YOUR_CID/character-hidden.json"; // <-- link to metadata for e.g. hidden opensea listing of token
  bool public paused = false; // <-- stop interaction witb contract
  bool public revealed = true; // <-- is the collection revealled yet?
  address public contractOwner; // <-- game dev/studio wallet address

  // charcter traits (on-chain) stored in a struct. 
  // id, dna, level, rarity, evac, tokenURI
  struct Char {
    uint256 id;
    uint256 dna;
    uint8 level;
    uint8 rarity;
    uint256 evac;
    string tokenURI;
  }
  // mapping char to token count, mapping the struct into a publicly accessible variable. 
  Char[maxSupply] public _tokenDetails;
  // set-up event for emitting once character minted to read out values
  event NewChar(address indexed owner, uint256 id, uint256 dna);
  mapping(address => uint256) public addressMintedBalance; // <-- used to check how many an account has minted for `maxMintAmountPerTx`

  // we begin constructing token: ERC721 standard
  // executed only once, invoked when contract is created. Person deploying the contract is the contract owner. 
  constructor() ERC721("Character", "CHAR") {
    contractOwner = msg.sender; // <-- the game dev/deploying the contract with that contract owner. 
  }

  // utils/helper funcs, this one generates a random number for our characters DNA. 
  function _createRandomNum(uint256 _mod) internal view returns (uint256) {
    uint256 randomNum = uint256(
      keccak256(abi.encodePacked(block.timestamp, msg.sender))
    );
    return randomNum % _mod;
  }

  /** functions to apply conditions to token mint/creation
   *  - condition: contract paused/unpaused
   *  - condition: insufficient account balance
   *  - condition: minting at least 1 or more
   *  - condition: total minted + this potential tx is under maxsupply
   *  - condition: minting limit per address
   */
   // thats one chonky modifier dayumm...
  modifier mintCompliance(uint256 _mintAmount) {
    require(!paused, "The contract is paused.");

    // condition: insufficient account balance
    require(msg.value <= msg.sender.balance, "Insufficient balance.");

    // condition: minting at least 1 or more
    require(
      _mintAmount > 0 && _mintAmount <= maxMintAmountPerTx,
      "Invalid mint amount."
    );

    // condition: total minted + this potential tx is under maxsupply
    require(
      _tokenIds.current() + _mintAmount <= maxSupply,
      "Max supply exceeded."
    );

    // condition: value more than fee
    // TODO: opensea won't let list with fee(?)
    require(msg.value >= fee * _mintAmount, "Insufficient funds.");

    uint256 ownerMintedCount = addressMintedBalance[msg.sender];
    // condition: minting limit per address
    require(
      ownerMintedCount + _mintAmount <= perAddressLimit,
      "Max NFT per address exceeded."
    );
    _;
  }

  // READ FUNCS

  /** func to get token details
   *  - token by id
   *  - returns array
   */
  function getTokenDetails(uint256 _id) public view returns (Char memory) { //uses mapping from char struct to read char attributes
    return _tokenDetails[_id];
  }

  /** func to get total supply
   *
   */
  function getTokenCirculations() public view returns (uint256) { //uses counter utility from openzeppelin
    return _tokenIds.current();
  }

  /** func to link token to metadata
   *
   */
// toekn URI reads out the metadata uri associated with a character
  function tokenURI(uint256 _id)   
    public
    view
    virtual
    override
    returns (string memory)
  {
    require(_exists(_id), "ERC721Metadata: URI query for nonexistent token");
    if (revealed == true) {
      return _tokenDetails[_id].tokenURI;
    } else {
      return notRevealedUri;
    }
  }

  /** contract-level metadata for OpenSea.
   *  - update for collection-specific metadata.
   */
  function contractURI() public pure returns (string memory) {
    return "ipfs://INSERT_YOUR_CID/characters.json"; // Contract-level metadata, example: this is a collection of jedi characters
  }

  // WRITE FUNCS
 // used to change the characters on chain, they are developer and player executable functions. 
  /**
   * func to mint/create token
   *  - amount to be minted/created
   *  - set link to token's metadata
   *  - emits array of new token's details
   */

// custom wrapped mint function that uses openzeppelin function, using mint compliance conditions. 
  function mintToken(uint256 _mintAmount, string memory _tokenURI)
    public
    payable
    mintCompliance(_mintAmount) 
  {
    _tokenIds.increment();
    uint256 newCharID = _tokenIds.current();

    _safeMint(msg.sender, newCharID);
    _setTokenURI(newCharID, _tokenURI);

    uint8 randRarity = uint8(_createRandomNum(100));
    uint256 randDna = _createRandomNum(10**16);

    // id, dna, level, rarity, evac, tokenURI
    Char memory newChar = Char(
      newCharID,
      randDna,
      1,
      randRarity,
      block.timestamp,
      _tokenURI
    );

    _tokenDetails[newCharID] = newChar;

    // check for addresses already minted
    for (uint256 i = 1; i <= _mintAmount; i++) {
      addressMintedBalance[msg.sender]++;
    }

    emit NewChar(msg.sender, newCharID, randDna);
  }

  /** onlyOwner and/or ownerOf
   * metadata versioning
   *  - update _tokenURI to metadata (previous version of metadata remains accessible)
   *  - only contract owner or token owner can execute func
   */
   // require function checks many things here 
  function updateBio(uint256 _id, string memory _uri) public {
    require(_exists(_id), "ERC721URIStorage: URI set of nonexistent token");
    require(ownerOf(_id) == msg.sender || contractOwner == msg.sender);
    _tokenDetails[_id].tokenURI = _uri;
    _setTokenURI(_id, _uri);
  }

  /** onlyOwner (contractOwner address) funcs
    
   * metadata versioning
   *  - update _tokenURI to metadata (previous version of metadata remains accessible)
   *  - only contract owner can execute func
   */
// only player in the game can trigger it. 
  function updateMetadata(
    uint256 _id,
    string memory _uri,
    bool _levelUp
  ) public onlyOwner {
    require(_exists(_id), "ERC721URIStorage: URI set of nonexistent token");
    Char storage char = _tokenDetails[_id];
    char.tokenURI = _uri;
    _setTokenURI(_id, _uri);
    // level up
    if (_levelUp == true) {
      char.level++;
    }
  }

  function setMaxMintAmountPerTx(
    uint256 _newPerAddressLimit,
    uint256 _maxMintAmountPerTx
  ) public onlyOwner {
    perAddressLimit = _newPerAddressLimit;
    maxMintAmountPerTx = _maxMintAmountPerTx;
  }
// allows change in metadata from a hidden version to reveal each tokens unique metadata. 
// like a hidden presale loopbox function. 
  function reveal() public onlyOwner {
    revealed = true;
  }
// adjust the fee applying to any function that has payable keyword
  function updateFee(uint256 _fee) external onlyOwner {
    fee = _fee;
  }

// allows withdrawal of any funds in the contract that get accumulated from the fees involved. 
  function withdraw() external payable onlyOwner {
    // This will transfer the remaining contract balance to the owner (contractOwner address).
    // Do not remove this otherwise you will not be able to withdraw the funds.
    // =============================================================================
    (bool os, ) = payable(owner()).call{value: address(this).balance}("");
    require(os);
    // =============================================================================
  }
}

```
* 1.2) ERC1155: For ingame objects (land and assets) : hybrid of ERC20 AND ERC721. Both these are based on deploying a new smart contract separately for every token type or collection. In ERC20, what is sent to wrong address is lost forever. Also it is not possible to obtain a token identifier directly, making transactions with these tokens difficult. Ex: buyer decides to buy 5 NFTS from you, you will now have to carry out 5 different transactions separately. This obviously increases gas fees by a lot. Moreover ERC20 AND ERC721 are very incompatible. This is why ERC1155 is useful, reducing the data to distinguish one token from another. You can also send different NFT's in one transaction. Network congestion is greatly reduced and so is the gas fees to be paid. Other perks: register both fungible and nonfungible tokens. Secure Token Transfer (using a function in the contract)
 
```Solidity
//NFT Token contract ERC1155 for objects akin to ingame Land/objects
// SPDX-License-Identifier: MIT

pragma solidity ^0.8.0;

// imports for 1155 token contract from Openzeppelin
// identical to character contract but there are some key differences with the token standards
// ERC1155 is different in the constructor, there is a link to the base URI of each assets metadata (here its asteroid)
import "@openzeppelin/contracts/token/ERC1155/ERC1155.sol";
// safeMath oversees the arithmetic operations and checks for Bugs
import "@openzeppelin/contracts/utils/math/SafeMath.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/utils/Counters.sol";
// coverts uint256 to ASCII string decimal represenation. 
import "@openzeppelin/contracts/utils/Strings.sol";

contract Object is ERC1155, Ownable {
  using Counters for Counters.Counter;
  using SafeMath for uint256;
  using Strings for string;
  Counters.Counter private _tokenIDS;

  uint256 public cost = 0.00 ether;
  uint256 public maxSupply = 10000;

  // Asteroid struct can be used within arrays and mappings
  struct Asteroid {
    uint256 id;
    uint256 detected;
    uint8 level;
    string tokenURI;
  }
  // mapping that reference each Asteroid by their token id
  // remember mappings are akin to dictionaries with KeyValue stores. 
  // mapping is converting the Uint256 to the Asteroid. Mapping name is _tokenDetails 
  mapping(uint256 => Asteroid) private _tokenDetails; // 0 -> however many get created
  string public notRevealedUri =
    "ipfs://QmYjmj6AgVxGvWUck4ufmVCt8FSKPcyPRydAkqmZZA21T3/asteroids-hidden.json";
  bool public paused = false;
  bool public revealed = false;

  string public name;
  string public symbol;
  uint256 public tokensInCirculation;

// the ipfs links to the base uri of each asteroids metada. This is efficient since we will
// be uploading all the metadata json files first to ipfs and then batch assign each asteroid token id
// to the metada link
// hence we will be able to mint all our asteroids all at once. We cannot do that with ERC721 or others 
  constructor()
    ERC1155("ipfs://QmPJvYnCSeZUyqdiNpEgv4KWBVWK1SEh2Y8X1uScXWCCYg/{id}.json")
  {
    name = "Asteroid";
    symbol = "AROID";
    tokensInCirculation = 0;
  }

  /** func to apply conditions to token mint/creation
   *  - condition: contract paused/unpaused
   *  - condition: insufficient account balance
   *  - condition: minting at least 1 or more
   *  - condition: total minted + this potential tx is under maxsupply
   *  - condition: minting limit per address
   */
  modifier spawnCompliance(uint256 _mintAmount) {
    require(!paused, "The contract is paused!");
    // condition: total minted + this potential tx is under maxsupply
    require(
      _tokenIDS.current() + _mintAmount <= maxSupply, //current() just gets the address
      "Max supply exceeded!" //just checking if max supply has been exceeded. 
    );
    _;
  }

  // READ FUNCS
 // URI's aid in the identification of tokens, API keys.
  // func to get tokenURI
  function uri(uint256 _id) public view override returns (string memory) {
    if (revealed == true) {
      return _tokenDetails[_id].tokenURI;
    } else {
      return notRevealedUri;
    }
  }

  /** func to get token details
   *  - token by id
   *  - returns array
   */
  function getTokenDetails(uint256 _id) public view returns (Asteroid memory) {
    return _tokenDetails[_id];
  }

  // func to get tokens in circulation
  function getTokenCirculations() public view returns (uint256) {
    return tokensInCirculation;
  }

  /** @dev Contract-level metadata for OpenSea. */
  // Update for collection-specific metadata.
  function contractURI() public pure returns (string memory) {
    return
      "ipfs://QmYjmj6AgVxGvWUck4ufmVCt8FSKPcyPRydAkqmZZA21T3/asteroids.json"; // Contract-level metadata
  }

  // WRITE FUNCS

  // single mint is our publicly exposed func, _mint is parent contract's mint func
  function spawn(uint256 _id, uint256 _amount) public onlyOwner {
    for (uint256 i = 0; i < _amount; i++) {
      // only owner address can mint owner_address, token_id, bytecode
      _tokenDetails[tokensInCirculation] = Asteroid(
        _id,
        block.timestamp,
        1,
        uri(_id)
      );
      _mint(msg.sender, tokensInCirculation, 1, ""); // <- '1' in 1155 = NFT
      // iterate circulating tokens by minted amount above
      tokensInCirculation++; //just adding to the assets in circulation. 
    }
  }

  // batch mint, big batch minting. 
  // much changes dont need to happen (for example the land in metaverse)
  function spawnBatch(
    address _to,
    uint256[] memory _ids,
    uint256[] memory _amounts
  ) external onlyOwner {
    _mintBatch(_to, _ids, _amounts, "");
    if (_ids.length > 0) {
      for (uint256 i = tokensInCirculation; i < _ids.length; i++) {
        // only owner address can mint owner_address, token_id, bytecode
        _tokenDetails[tokensInCirculation] = Asteroid( //the struct Asteroid. 
          i,
          block.timestamp,
          0,
          uri(i)
        );
        // iterate circulating tokens by minted amount above
        tokensInCirculation++; // minting of assets in big batches. 
      }
    }
  }

// burning a token effectively removes it from circulation
// this effectively reduces the supply of the token in the ecosystem

  function burn(uint256 _id, uint256 _amount) external {
    _burn(msg.sender, _id, _amount);
  }

// burning many at the same time
  function burnBatch(uint256[] memory _ids, uint256[] memory _amounts)
    external
  {
    _burnBatch(msg.sender, _ids, _amounts);
  }

  function burnForMint(
    address _from,
    uint256[] memory _burnIds,
    uint256[] memory _burnAmounts,
    uint256[] memory _mintIds,
    uint256[] memory _mintAmounts
  ) external onlyOwner {
    _burnBatch(_from, _burnIds, _burnAmounts);
    _mintBatch(_from, _mintIds, _mintAmounts, "");
  }
// setting new cost after burning batch of tokens ?
  function setCost(uint256 _newCost) public onlyOwner {
    cost = _newCost;
  }

  /** onlyOwner (contractOwner address) funcs
   */
  // set hidden data
  function setNotHiddenURI(string memory _notRevealedURI) public onlyOwner {
    notRevealedUri = _notRevealedURI;
  }

  // reveal hidden data // not sure what this is doing. why if revealed == true we are setting revealed to false ?
  function reveal() public onlyOwner {
    if (revealed == true) {
      revealed = false;
    } else {
      revealed = true;
    }
  }

  function withdraw() external payable onlyOwner {
    // This will transfer the remaining contract balance to the owner (contractOwner address).
    // Do not remove this otherwise you will not be able to withdraw the funds.
    // =============================================================================
    (bool os, ) = payable(owner()).call{value: address(this).balance}("");
    require(os);
    // =============================================================================
  }
}
```
* 1.3) ERC20: Using the contract code once you can create tokens. Makes token creation significantly faster. Contains 6 mandatory and 3 optional functions your smart contract must have. Mandatory: Total Supply, Balance Of, Transfer, Transfer from, Approve, Allowance. Optional functions: Name, Symbol, Separability. In Sandbox used for : Sand, Gem and Catalysts tokens. 
 
```Solidity
// NFT Sand Contract picked up straight from sandbox-smart-contracts/src/solc_0.8/Sand/SandBaseToken.sol
// This is following a ERC20 infrastructure. They are removing ERC20execute extension. 
// SPDX-License-Identifier: MIT

pragma solidity 0.8.2;

import "../common/BaseWithStorage/ERC20/extensions/ERC20BasicApproveExtension.sol";
import "../common/BaseWithStorage/ERC20/ERC20BaseToken.sol";
// ERC20 Execute Extension was part of the SandBaseToken contract. 
contract SandBaseToken is ERC20BaseToken, ERC20BasicApproveExtension {
    constructor(
        address sandAdmin,
        address executionAdmin,
        address beneficiary,
        uint256 amount
    ) ERC20BaseToken("SAND", "SAND", sandAdmin, executionAdmin) {
        _admin = sandAdmin;
        if (beneficiary != address(0)) {
            uint256 initialSupply = amount * (1 ether);
            _mint(beneficiary, initialSupply);
        }
    }
}
```

## Supporting Code
Code of similar format is used extensively. Hunch: They are supporting and connecting the smart contracts.
```Typescript
// sandbox-smart-contracts/deploy_polygon/03_sand/01_deploy_base_sand_token.ts /
// *adding L2 deploy tags and ensuring admin roles are upto date.*
// curly braces used to import named imports, this is a file or module that is 
// exporeted from a file without the default keyword. Files and folders and commands
// from hardhat are now available for us to use. This will be beneficial for our future
// development. Hardhat gives us many features for our smart contract development
import {HardhatRuntimeEnvironment} from 'hardhat/types';

// hardhat deploy allows us to write deploy scripts in the deploy folder. You can also ensure
// these scripts are executed in test too. So if multiple tests use the same contract, 
// the deployment will be executed once. 
import {DeployFunction} from 'hardhat-deploy/types';

// importing the ability to skip the piece of code unless we are testing
import {skipUnlessTest} from '../../utils/network';

// making the function a constanat . we dont want this to be modified when called .
// it is a recommended practice to make as many functions const as possible so 
// that bad/accidental changes are avoided. 
// this function further uses the runtime environment which contains 
// all the functionality hardhat exposes when running a task, test or script.
//  HARDHAT IS THE HRE. we are getting an instance of HRE
const func: DeployFunction = async function (hre: HardhatRuntimeEnvironment) {
  const {deployments, getNamedAccounts} = hre;
  const {deploy} = deployments;

// we are extensively using HARDHAT to manage and automate the recurring 
// tasks inherent to developing smart contracts and dApps.
  const {sandBeneficiary, deployer} = await getNamedAccounts(); // getting the public keys
// this is the initial supply of the token to be minted with the deployment of the contract, 
// If total supply is greater than initial supply more tokens will be minted in the future. 
  const supply = '3000000000';

// await is being used inside an async function. It usually waits for a promise to get its
// fulfillment value. A promise will check if an asynchronous actions is a success or a failure
// asynchronous method returns a promise to supply the value at some point in the future.
  await deploy('SandBaseToken', { //here tokens will get deployed. with some values being verified
    from: deployer,
    args: [deployer, deployer, sandBeneficiary, supply],
    log: true,
    skipIfAlreadyDeployed: true,
  });
};
//used to export value from javascript module
export default func;
// .tags are for syntax ?
func.tags = ['SandBaseToken', 'SandBaseToken_deploy', 'L2'];
// using the skipping ability from the imports above. 
func.skip = skipUnlessTest;
```