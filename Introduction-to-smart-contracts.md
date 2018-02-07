# Introduction to smart contracts  


To write a smart contract, there are different language possibilities. The actively developed ones are Solidity, which is similar to JavaScript and has the .sol file extension, and Vyper, a Python-like language with extension .v.py. Outdated languages include Serpent, the predecessor of Vyper, and LLL, the Lisp-Like-Language. Contracts can be deployed on any smart-contract-compatible blockchain, each with varying degrees of flexibility. Ethereum is the most dominant technology since its virtual machine, the Ethereum Virtual Machiche (EVM), is turing complete and allows for unlimited processing capability. There are several different Ethereum client implementations in languages like Go (go-ethereum), C++ (cpp-ethereum), Python (pyethapp), Java (Java(J)), etc. Here we use go-ethereum, commonly referred to as [[geth| Geth]].   


Contracts in [[Solidity|Solidity]] are similar to classes in object-oriented languages. Each contract can contain declarations of [State Variables](http://solidity.readthedocs.io/en/develop/structure-of-a-contract.html?highlight=enum#structure-state-variables), [Functions](http://solidity.readthedocs.io/en/develop/structure-of-a-contract.html?highlight=enum#structure-functions), [Function Modifiers](http://solidity.readthedocs.io/en/develop/structure-of-a-contract.html?highlight=enum#structure-function-modifiers), [Events](http://solidity.readthedocs.io/en/develop/structure-of-a-contract.html?highlight=enum#structure-events), [Structs Types](http://solidity.readthedocs.io/en/develop/structure-of-a-contract.html?highlight=enum#structure-structs-types) and [Enum Types](http://solidity.readthedocs.io/en/develop/structure-of-a-contract.html?highlight=enum#structure-enum-types). Furthermore, contracts can inherit characteristics from other contracts. This is very useful to simplify code as common traits of contracts don't need to be rewritten and all contracts can be expressed in smaller, more readable chunks. An example of inheritance is available [here](https://github.com/ethereum/go-ethereum/wiki/Contract-Tutorial#your-first-citizen-the-greeter).

## Creating a currency

To explain the above mentioned different concepts of a smart contract, take the following contract as an example. It implements the simplest form of a cryptocurrency.  

```Solidity
    pragma solidity ^0.4.0;
    
    contract AIFMRMCoin {


        address public minter;

        mapping (address => uint) public balances;
    
        event Sent(address from, address to, uint amount);

        function AIFMRMCoin() {
            minter = msg.sender;
        }
    
        function mint(address receiver, uint amount) {
            if (msg.sender != minter) return;
            balances[receiver] += amount;
        }
    
        function send(address receiver, uint amount) {
            if (balances[msg.sender] < amount) return;
            balances[msg.sender] -= amount;
            balances[receiver] += amount;
            Sent(msg.sender, receiver, amount);
        }
    }  
```

The line `address public minter` declares a state variable `minter` of type address that is publicly accessible. The `address` type is a 160-bit value that does not allow any arithmetic operations. It is suitable for storing addresses of other contracts or external operators. Your deployed contract will have its own contract address (different from the deployer’s address) on the blockchain. This address is accessible in a Solidity contract using the keyword `this`, e.g. `myAddress = this` stores the public address of the deployed contract under the variable `myAddress`. The keyword `public` automatically generates a getter-function that allows you to access the current value of the state variable. This function can  be either be called internally or via transactions from other contracts or users. Without this keyword, other contracts have no possibility to access the variable.  

The next line, `mapping (address => uint) public balances`, also creates a public state variable, `balances`,  that allows addresses to be mapped to unsigned integers. The concept is comparable to a python dictionary or a Java Map. Keys are stored together with their values. Since the variable is public, there is no need to define a getter-function but it is defined automatically. The following snippet shows this function. `balances` returns a particular `uint` corresponding to an input `address _account`. 

    function balances(address _account) returns (uint) {
        return balances[_account];
    }  

Getter functions have external visibility. If a concept is accessed internally (i.e. without `this.`), it is evaluated as a state variable. If it is accessed externally (i.e. with `this.`), it is evaluated as a function.


    contract C {
        uint public data;
        function x() {
            data = 3; // internal access
            uint val = this.data(); // external access
        }
    }  

The line `event Sent(address from, address to, uint amount)` declares the event `Sent`, which is executed in the last line of the function `send`. User interfaces are able to listen to events being fired on the blockchain without much cost. As soon as it is fired, the listener will also receive the arguments `from`, `to` and `amount`, which makes it easy to track transactions. Events allow light clients to track and react to transactions efficiently. 

When a contract is created, its constructor (a function with the same name as the contract) is executed only once and never again. While deploying the contract, the constructor is invoked and is used to initialize the state variables. Here `AIFMRMCoin()` serves as the constructor. It permanently stores the address of the person creating the contract. The information is retrieved from the global variable `msg`, that contains some properties which allow access to the blockchain. `msg.sender` always stores the address of the user or contract executing the current (external) function call.  

The two functions `mint` and `send` are accessible to users and contracts alike. They are public by default. `mint`, however, can only be successfully executed by the creator of the contract because it checks if the message sender is the minter. If another user calls this function, it will return without executing the mining. The `mint` function controls the supply of the currency by issuing new coins to the creator of the contract. 

On the other hand, `send` can be used by anyone who already has some of these coins to send coins to somebody else. Note that if you use this contract to send coins to an address, you will not see these coins when you look at that address on an Ethereum blockchain explorer because the balance is only stored in the data storage of that particular coin contract. By the use of events, however, it is relatively easy to create your own “blockchain explorer” that tracks transactions and balances of your new coin. 


## Supply chain management  

Let's have a look at anouther example to learn about further concepts of a smart contract. 
The example below shows how a relatively simple smart contract can be used in the supply chain management process.

```Solidity
    pragma solidity ^0.4.11;

    contract Purchase {
        uint public value;
        address public seller;
        address public buyer;
        enum State {Created, Locked, Inactive}
        State public state;
        uint trackingNo = 0;

        struct Shipment {
            uint trackingNumber;
            address from;
            address to;
            uint quantity;
        }

        function Purchase () payable {
            buyer = msg.sender;
        }

        modifier condition(bool _condition) {
            require(_condition);
            _;
        }

        modifier onlyBuyer() {
            require(msg.sender == buyer);
            _;
        }

        modifier onlySeller() {
            require(msg.sender == seller);
            _;
        }

        modifier inState(State _state) {
            require(state == _state);
            _;
        }

        mapping (uint => Shipment) shipmentList;    
        event Aborted();
        event PurchaseConfirmed(address from, address to, uint _quantity);
        event ItemShipped(uint trackingNumber, address to, uint _quantity);
        event ItemReceived(uint trackingNumber, uint _quantity);

        //The buyer places an order and sends ether to the contract to be 
        //placed in escrow until the transaction is completed 
        function placeOrder ()
            inState(State.Created)
            payable
        {
            value = msg.value;
        }

        //The buyer has the option to abort the contract before it is signed
        //by the seller
        function abort  ()
            onlyBuyer
            inState(State.Created)
        {
            Aborted();
            state = State.Inactive;
            buyer.transfer(this.balance);
        }

        /// Confirm the purchase order as seller.
        function confirmPurchase()
            inState(State.Created)
        {
            seller = msg.sender;
            PurchaseConfirmed(seller, buyer, value);
            state = State.Locked;
        }



        function shipProduct() public 
            onlySeller
            inState(State.Locked)
        {
            // increase the tracking number
            trackingNo++;
            
            // store the shipment information
            shipmentList[trackingNo] = Shipment(trackingNo, seller, buyer, value);
            ItemShipped(trackingNo, buyer, value);
        }


        /// Confirm that the buyer received the item.
        /// This will release the locked ether to the seller
        function confirmReceived()
            onlyBuyer
            inState(State.Locked)
        {
            ItemReceived(trackingNo, value);
            state = State.Inactive;
            seller.transfer(value);
        }
        
        //Buyer can place a new order with a different seller using same contract
        function newOrder ()
            onlyBuyer
            inState(State.Inactive)
        {
         state = State.Created;
        }
    } 
```

As in the previous example, the first three lines of the contract declare the three publicly accessible state variables `value`, `seller` and `buyer` along with their types. The line `enum State { Created, Locked, Inactive }` introduces a new concept. [Enums](http://solidity.readthedocs.io/en/develop/types.html#enums) are one way of creating a user-defined type in Solidity. This line creates a new type, `State`, that can only take the values in the user defined list `{ Created, Locked, Inactive }`.  `struct Shipment { ...` also introduces a new type. [Structs](http://solidity.readthedocs.io/en/develop/types.html#structs) are custom defined types that can be used to group several variables of different types. 

The function`Purchase` serves as the constructor of the contract. It is very important for the constructor to be marked with the `payable` modifier (discussed below). If not, the contract will reject all Ether sent to it upon creation. 

[Modifiers](http://solidity.readthedocs.io/en/develop/contracts.html#function-modifiers) can be used to easily change the behavior of functions. They can automatically check a condition prior to executing the function. Multiple modifiers can be applied to a function by specifying them in a whitespace-separated list and they will be evaluated in the order presented. For example, the function `abort` uses the modifiers `onlyBuyer` and `inState(State.Created)`. Therefore the function can only be executed by the address listed as the buyer, only when the contract is in the user defined state *Created*. Any other conditions will return an error.

As previously mentioned, contracts also have the ability to receive and store Ether, the currency embedded in Ethereum. In order to receive Ether to be placed in escrow until completion of the transaction, this contract uses the `placeOrder` function. Any transaction sent to the contract will have the amount stored in the global variable `msg.value`. Contracts store this value in Wei, the smallest denomination of Ether.


[Remix](http://remix.ethereum.org/) provides an interactive environment to compile and deploy smart contracts on a javascript virtual machine. Documentation and tutorials on how to use Remix is available [here](https://remix.readthedocs.io/en/latest/). Information on Ethereum contract security techniques and tips is available [here](https://github.com/ConsenSys/smart-contract-best-practices)

## Voting with delegation 

The code below will set up a smart contract that can be used to create a ballot for voting, that allows for delegation and computes the winning proposal. 

```Solidity
    pragma solidity ^0.4.11;

    contract Ballot {
        struct Voter {
            uint weight; // weight is accumulated by delegation
            bool voted;  // if true, that person already voted
            address delegate; // person that the voter has delegated to
            uint vote;   // index of the voted proposal
        }

        struct Proposal {
            bytes32 name;   // short name of the proposed candidate or option(up to 32 bytes)
            uint voteCount; // number of accumulated votes
        }

        address public chairperson;

        mapping(address => Voter) public voters;

        Proposal[] public proposals; // A dynamically-sized array of `Proposal` structs.

        /// Create a new ballot to choose one of `proposalNames`.

        function Ballot(bytes32[] proposalNames) public {
            chairperson = msg.sender;
            voters[chairperson].weight = 1;

            // For each of the provided proposal names, create a new proposal object and add it to the end of the array.
            for (uint i = 0; i < proposalNames.length; i++) {
                proposals.push(Proposal({
                    name: proposalNames[i],
                    voteCount: 0
                }));
            }
        }

        function giveRightToVote(address voter) public {
            require((msg.sender == chairperson) && !voters[voter].voted && (voters[voter].weight == 0)); 
            voters[voter].weight = 1;
        }

        function delegate(address to) public {
            Voter storage sender = voters[msg.sender];
            require(!sender.voted);  

            require(to != msg.sender); // Self-delegation is not allowed.

            // Forward the delegation as long as `to` also delegated.
            while (voters[to].delegate != address(0)) {
                to = voters[to].delegate;

                require(to != msg.sender);
            }

            sender.voted = true;
            sender.delegate = to;
            Voter storage delegate = voters[to];
            if (delegate.voted) {
                proposals[delegate.vote].voteCount += sender.weight;
            } else {
                delegate.weight += sender.weight;
            }
        }

        function vote(uint proposal) public {
            Voter storage sender = voters[msg.sender];
            require(!sender.voted);
            sender.voted = true;
            sender.vote = proposal;

            proposals[proposal].voteCount += sender.weight;
        }

        function winningProposal() public view
                returns (uint winning_Proposal)
        {
            uint winningVoteCount = 0;
            for (uint p = 0; p < proposals.length; p++) {
                if (proposals[p].voteCount > winningVoteCount) {
                    winningVoteCount = proposals[p].voteCount;
                    winning_Proposal = p;
                }
            }
        }

        function winnerName() public view
                returns (bytes32 winner_Name)
        {
            winner_Name = proposals[winningProposal()].name;
        }
    }
```

The first few lines of this contract set up the objects required for the contract to function, using methods previously discussed. [Structs](http://solidity.readthedocs.io/en/develop/types.html#structs) are defined for voters and the proposals. The mapping `mapping(address => Voter) public voters`, declares a state variable that stores a `Voter` struct for each possible address.  

Solidity also allows the creation of dynamically-sized arrays of any type. `Proposal[] public proposals` creates a dynamically-sized array of `Proposal` structs. Using loops, these arrays can be appended. In the `Ballot` function, a loop is used to append the array of `Proposal` structs with the `proposalNames` array used as input. The for loop `for (uint i = 0; i < proposalNames.length; i++)` goes through the input array and appends each element one by one (NB. the indexes of an array of length `n` start at `0` and end at `n-1`). `Proposal({...})` creates a temporary `Proposal` object and `proposals.push(...)` appends it to the end of `proposals`. This is repeated until the array has been exhausted.  

Instead of using modifiers as we did in the previous example, one may also explicitly state the execution conditions inside the function and this will work in exactly the same way as a modifier. The function `giveRightToVote` gives the voter identified by the input address the right to vote and may only be called by the ballot chairperson. Furthermore, the voter must not have previously voted on the ballot and the weight of their vote must equal zero.  

The line `Voter storage sender = voters[msg.sender]` in the `delegate` function creates a reference of type `Voter` to `voters[msg.sender]` and names it `sender` e.g. any changes to `sender.voted` will modify `voters[msg.sender].voted`. Because a voter can delegate their vote to another voter that has already delegated their vote, it is necessary to conduct forward delegation in this instance. The while loop in the `delegate` function takes care of this. In general, such loops are very dangerous, because if they run too long, they might need more gas than is available in a block. In this case, the delegation will not be executed, but in other situations, such loops might cause a contract to get "stuck" completely. For example, one can create an infinite loop by delegating a vote back to the sender of the delegation. However, the condition `require(to != msg.sender)` prevents this from happening.  

Once the correct delegate has been identified, the votes of the sender are directly added to the number of votes of the delegates preferred proposal, if these delegates have already voted. If they haven't voted, the weight of their vote is adjusted accordingly. The `vote` function allows voters to give their votes, including those delegated to them to `proposals[proposal].name`. If `proposal` is out of the range of the array, it will automatically throw an exception and revert all changes.

The `winningProposal` function computes the winning proposal by looping through the vote counts of all proposals and identifying the one with the most votes. The function returns the index of the winner contained in the proposals array. `winnerName` calls `winningProposal` to retrieve the index of the winner and then returns the name of the winner.  

## Crowdfunding contract

The following example shows how to setup a contract for a crowdfunding campaign.  

```Solidity
    pragma solidity ^0.4.11;

    contract CrowdFunder {
        
        address public creator;
        address public fundRecipient; // creator may be different from recipient of the funds
        uint public minimumToRaise;
        string campaignUrl; 

        enum State {
            Fundraising,
            ExpiredRefund,
            Successful,
            Closed
        }

        struct Contribution {
            uint amount;
            address contributor;
        }

        State public state = State.Fundraising;
        uint public totalRaised;
        uint public currentBalance;
        uint public raiseBy;
        uint public completeAt;
        Contribution[] contributions;

        event LogFundingReceived(address addr, uint amount, uint currentTotal);
        event LogWinnerPaid(address winnerAddress);
        event LogFunderInitialized(
            address creator,
            address fundRecipient,
            string url,
            uint _minimumToRaise, 
            uint256 raiseBy
        );

        modifier inState(State _state) {
            require (state == _state);
            _;
        }

        modifier isCreator() {
            require (msg.sender == creator);
            _;
        }

        modifier atEndOfLifecycle() {
            require(((state == State.ExpiredRefund || state == State.Successful) && completeAt + 1 hours < now));
            _;
        }

        function CrowdFunder(
            uint timeInHoursForFundraising,
            string _campaignUrl,
            address _fundRecipient,
            uint _minimumToRaise)
        {
            creator = msg.sender;
            fundRecipient = _fundRecipient;
            campaignUrl = _campaignUrl;
            minimumToRaise = _minimumToRaise* 1000000000000000000; //convert to wei
            raiseBy = now + (timeInHoursForFundraising * 1 hours);
            currentBalance = 0;
            LogFunderInitialized(
                creator,
                fundRecipient,
                campaignUrl,
                minimumToRaise,
                raiseBy);
        }

        function contribute() public inState(State.Fundraising) payable returns (uint256) {
            contributions.push(
                Contribution({
                    amount: msg.value,
                    contributor: msg.sender
                    })
                );
            totalRaised += msg.value;
            currentBalance = totalRaised;
            LogFundingReceived(msg.sender, msg.value, totalRaised);

            checkIfFundingCompleteOrExpired();
            return contributions.length - 1; // transaction id
        }

        function checkIfFundingCompleteOrExpired() {
            if (totalRaised > minimumToRaise) {
                state = State.Successful;
                payOut();
            } else if ( now > raiseBy )  {
                state = State.ExpiredRefund; 
            }
            completeAt = now;
        }

        function payOut() public inState(State.Successful) {
            require(fundRecipient.send(this.balance));
            state = State.Closed;
            currentBalance = 0;
            LogWinnerPaid(fundRecipient);
        }

        function getRefund(uint256 id) public inState(State.ExpiredRefund) returns (bool) {
            require (contributions.length <= id || id < 0 || contributions[id].amount == 0 );

            uint amountToRefund = contributions[id].amount;
            contributions[id].amount = 0;

            if(!contributions[id].contributor.send(amountToRefund)) {
                contributions[id].amount = amountToRefund;
                return false;
            }
            else{
                totalRaised -= amountToRefund;
                currentBalance = totalRaised;
            }

            return true;
        }

        function removeContract() public isCreator() atEndOfLifecycle() {
            selfdestruct(msg.sender);
        }
    }
``` 

This contract is designed to function such that if the target set by the funding campaign is not reached within the required time, all contributors are entitled to a refund. If the target is reached, the campaign immediately stops and all funds raised are sent to the beneficiary specified on creation of the contract in the constructor. 

A record of all contributions are stored in the dynamically sized array of type `Contribution`. The function modifier `atEndOfLifecycle` is intended to restrict the the conditions under which the contract can be destructed. The creator must wait for 1 hour after the final contract state (Successfull of ExpiredRefund) before it can be destructed. However, `now` does not neccessarily refer to the current time but it is an alias for `block.timestamp`, which can be influenced by miners to a certain degree. This makes it possible for a contract to remain open even after its intended lifespan has been reached due to delays in the posting of blocks. The deadline for fundraising is given by the expression `raiseBy = now + (timeInHoursForFundraising * 1 hours)`.

If the fundraising campaign was unsuccessful and the contract has expired, contributers are able to collect refunds by calling `getRefund(id)`. 

<!-- Any funds that have not been claimed within an hour of the contracts expiry will be sent to the creator of the contract once it has been destructed.    -->

## Smart Identity  

As a final and more complex example, have a look at the following contract.

```Solidity

    pragma solidity ^0.4.0;

    contract SmartIdentity {

        address private owner;
        address private override;
        uint private blocklock;
        string public encryptionPublicKey;
        string public signingPublicKey;

        uint constant BLOCK_HEIGHT = 20;

        // Status Level Scale: 
        uint constant ERROR_EVENT = 1;          //Error: error conditions
        uint constant WARNING_EVENT = 2;        //Warning: warning conditions
        uint constant SIG_CHANGE_EVENT = 3;     //Significant Change: Significant change to condition
        uint constant INFO_EVENT = 4;           //Informational: informational messages
        uint constant DEBUG_EVENT = 5;          //Verbose: debug-level messages

        struct Attribute {
            bytes32 hash;
            mapping(bytes32 => Endorsement) endorsements;
        }

        struct Endorsement {
            address endorser;
            bytes32 hash;
            bool accepted;   // - Accepted Status - true if the user has accepted the endorsement
        }

        modifier onlyBy(address _account) {
            require (msg.sender == _account)
            _;
        }

        /**
         * Modifier to prevent change if the block height is too low.
         * This has been set at 20 for testing purposes, and should
         * be made longer to better protect the contract from significant
         * ownership changes.
         */

        modifier checkBlockLock() {
            require (blocklock + BLOCK_HEIGHT < block.number)
            _;
        }

        modifier blockLock() {
            blocklock = block.number;
            _;
        }

        mapping(bytes32 => Attribute) public attributes;

        event ChangeNotification(address indexed sender, uint status, bytes32 notificationMsg);


        function SmartIdentity() {
            owner = msg.sender;
            override = owner;
            blocklock = block.number - BLOCK_HEIGHT;
        }

        // Uses Status Level Scale defined above
        function sendEvent(uint _status, bytes32 _notification) internal returns(bool) {
            ChangeNotification(owner, _status, _notification);
            return true;
        }

         /* This function gives the override address the ability to change owner.
          * This could allow the identity to be moved to a multi-sig contract.
         */

        function setOwner(address _newowner) 
        onlyBy(override) 
        checkBlockLock() 
        blockLock() 
        returns(bool) {
            owner = _newowner;
            sendEvent(SIG_CHANGE_EVENT, "Owner has been changed");
            return true;
        }

        /*
         * Cosmetic function for the override account holder to check that their
         * permissions on the contract have been set correctly.
         */

        function getOwner() 
        onlyBy(override) 
        returns(address) {
            return owner;
        }

        /*
         * The override address is another ethereum address that can reset the owner.
         * In practice this could either be another multi-sig account, or another
         * smart contract that this control could be delegated to.
         */

        function setOverride(address _override) 
        onlyBy(owner)
        checkBlockLock()
        blockLock()
        returns(bool) {
            override = _override;
            sendEvent(SIG_CHANGE_EVENT, "Override has been changed");
            return true;
        }

        /*
         * This function removes the override by the owner 
         */

        function removeOverride() 
        onlyBy(owner) 
        checkBlockLock() 
        blockLock() 
        returns(bool) {
            override = owner;
            sendEvent(SIG_CHANGE_EVENT, "Override has been removed");
            return true;
        }

        /*
         * Adds an attribute, with an empty list of endorsements.
         */

        function addAttribute(bytes32 _hash) 
        onlyBy(owner) 
        checkBlockLock() 
        returns(bool) {
            var attribute = attributes[_hash];
            if (attribute.hash == _hash) {
                sendEvent(SIG_CHANGE_EVENT, "A hash exists for the attribute");
                revert();
            }
            attribute.hash = _hash;
            sendEvent(INFO_EVENT, "Attribute has been added");
            return true;
        }

        /*
         * Removes an attribute from a contract.
         */

        function removeAttribute(bytes32 _hash)
        onlyBy(owner)
        checkBlockLock()
        returns(bool) {
            var attribute = attributes[_hash];
            if (attribute.hash != _hash) {
                sendEvent(WARNING_EVENT, "Hash not found for attribute");
                revert();
            }
            delete attributes[_hash];
            sendEvent(SIG_CHANGE_EVENT, "Attribute has been removed");
            return true;
        }

        /*
         * This updates an attribute by removing the old one first, and then
         * adding the new one
         */

        function updateAttribute(bytes32 _oldhash, bytes32 _newhash) 
        onlyBy(owner)
        checkBlockLock()
        returns(bool) {
            sendEvent(DEBUG_EVENT, "Attempting to update attribute");
            removeAttribute(_oldhash);
            addAttribute(_newhash);
            sendEvent(SIG_CHANGE_EVENT, "Attribute has been updated");
            return true;
        }

        /*
         * Adds an endorsement to an attribute; must provide a valid attributeHash.
         */

        function addEndorsement(bytes32 _attributeHash, bytes32 _endorsementHash) returns(bool) {
            var attribute = attributes[_attributeHash];
            if (attribute.hash != _attributeHash) {
                sendEvent(ERROR_EVENT, "Attribute doesnt exist");
                revert();
            }
            var endorsement = attribute.endorsements[_endorsementHash];
            if (endorsement.hash == _endorsementHash) {
                sendEvent(ERROR_EVENT, "Endorsement already exists");
                revert();
            }
            endorsement.hash = _endorsementHash;
            endorsement.endorser = msg.sender;
            endorsement.accepted = false;
            sendEvent(INFO_EVENT, "Endorsement has been added");
            return true;
        }

        /*
         * Owner can mark an endorsement as accepted.
         */

        function acceptEndorsement(bytes32 _attributeHash, bytes32 _endorsementHash) 
        onlyBy(owner) 
        returns(bool) {
            var attribute = attributes[_attributeHash];
            var endorsement = attribute.endorsements[_endorsementHash];
            endorsement.accepted = true;
            sendEvent(SIG_CHANGE_EVENT, "Endorsement has been accepted");
        }

        /*
         * Checks that an endorsement _endorsementHash exists for the attribute _attributeHash.
         */

        function checkEndorsementExists(bytes32 _attributeHash, bytes32 _endorsementHash) returns(bool) {
            var attribute = attributes[_attributeHash];
            if (attribute.hash != _attributeHash) {
                sendEvent(ERROR_EVENT, "Attribute doesnt exist");
                return false;
            }
            var endorsement = attribute.endorsements[_endorsementHash];
            if (endorsement.hash != _endorsementHash) {
                sendEvent(ERROR_EVENT, "Endorsement doesnt exist");
                return false;
            }
            if (endorsement.accepted == true) {
                sendEvent(INFO_EVENT, "Endorsement exists for attribute");
                return true;
            } else {
                sendEvent(ERROR_EVENT, "Endorsement hasnt been accepted");
                return false;
            }
        }

        /*
         * Allows only the person who gave the endorsement the ability to remove it.
         */

        function removeEndorsement(bytes32 _attributeHash, bytes32 _endorsementHash) returns(bool) {
            var attribute = attributes[_attributeHash];
            var endorsement = attribute.endorsements[_endorsementHash];
            if (msg.sender == endorsement.endorser) {
                delete attribute.endorsements[_endorsementHash];
                sendEvent(SIG_CHANGE_EVENT, "Endorsement removed");
                return true;
            }
            if (msg.sender == owner && endorsement.accepted == false) {
                delete attribute.endorsements[_endorsementHash];
                sendEvent(SIG_CHANGE_EVENT, "Endorsement denied");
                return true;
            }
            sendEvent(SIG_CHANGE_EVENT, "Endorsement removal failed");
            revert();
        }

        /*
         * Allows only the account owner to create or update encryptionPublicKey
         */

        function setEncryptionPublicKey(string _myEncryptionPublicKey) 
        onlyBy(owner) 
        checkBlockLock() 
        returns(bool) {
            encryptionPublicKey = _myEncryptionPublicKey;
            sendEvent(SIG_CHANGE_EVENT, "Encryption key added");
            return true;
        }

        /*
         * Allows only the account owner to create or update signingPublicKey
         */

        function setSigningPublicKey(string _mySigningPublicKey) 
        onlyBy(owner) 
        checkBlockLock() 
        returns(bool) {
            signingPublicKey = _mySigningPublicKey;
            sendEvent(SIG_CHANGE_EVENT, "Signing key added");
            return true;
        }

        /*
         * Kills the contract and prevents further actions on it.
         */
         
        function kill() 
        onlyBy(owner) 
        returns(uint) {
            suicide(owner);
            sendEvent(WARNING_EVENT, "Contract killed");
        }
    }
```

This contract is designed to function as a smart identity. Each  identity is stored on the blockchain in the from of a smart contract with multiple attributes e.g. An individual's smart ID can contain information about his/her passport, national ID card and birth certificate. Hashes are used instead of actual information for security reasons

In brief, this contract functions as follows: A user can create an identity by executing the contract and adding attributes relevant to his identity. The validity of these attributes is subsequently performed by other users who may choose to endorse a specific attribute. The owner of the identity publishes a public key which can be used by these endorsers to decrypt each attributes hash and confirm its authenticity. Ownership of the identity can be transfered to another address.

Just like previous examples, everything before the constructor `SmartIdentity` is used to set up the variables and modifiers to be used within the contract. The `Attribute` [struct](http://solidity.readthedocs.io/en/develop/structure-of-a-contract.html?highlight=enum#structure-structs-types) demonstrates how mappings can also be used within structs. Each attribute will therefore contain a hash of information and a struct of type `Endorsement`, allowing the storage of more information on the endorser. The `onlyBy` function modifier is used to place a constraint on the user that can call the function. `checkBlockLock` is used to prevent frequent significant changes to the ownership of the identity. If as many blocks as the block hight defines have not been mined since the last change, the user will have to wait before the function can be used. It can be adjusted by changing the value of `BLOCK_HEIGHT`, which has been set to 20. `blockLock` will set the current block as the blocklock. The function `sendEvent` is used to execute the event defined as `ChangeNotification`. Inputs for this function are a status level scale code as defined at the beginning of the contract and a short description of the event.

`setOwner` gives the address holding override privileges the ability to change the owner of the identity. This could be done in instances where the identity is to be moved to another contract e.g. a contract used to manage the identity of a business can be moved to a multi-sig contract that reflects a change in the ownership structure. Because this is a significant change to the contract, an event is sent containing the corresponding status level code. This function also shows us how the blocklock is used. Before execution, it checks that the blocklock is exceeded by the block hight and sets a new blocklock. 

The `setOverride` function allows only the owner of the contract to assign override privileges to another address and `removeOverride` removes these priviliges by setting it back to the default of the contract owner.

The function `addAttribute` adds an attribute, which is a struct containing the input hash and an empty list of endorsements. However, this function first checks if this particular attribute already exists by checking if the hash is already included in the list `attributes`. Therefore, a local variable is defined by `var attribute = attributes[_hash]`. If the hash is already included in `attributes`, it will be assigned to `attribute`. If not, this variable is empty. If the latter is the case, the attribute will be added.

`removeAttribute` functions in a similar manner, the difference being that it removes the attribute and its hash. `updateAttribute` allows the owner to update an attribute by removing the old one first, and then adding the new one.  

In order to add an endorsement, the function `addEndorsement` requires a valid attribute hash as input. Therefore, the function first checks the input hash against an array of valid hashes to establish its validity. Thereafter, the endorsement is added only if it doesn't already exist. The owner of the contract can accept an endorsement using the `acceptEndorsement` function and also retains the right to reject an endorsement, only if it hasn't already been accepted, by using the `removeEndorsement` function. If the endorser calls the `removeEndorsement` the endorsement will be removed. The line 
```
delete attribute.endorsements[_endorsementHash]
```
removes the corresponding endorsement from the array of endorsements for the specified attribute. The function `checkEndorsementExists` can be called by anyone who wishes to check if an endorsement exists for a attribute, by supplying the hashes of both the attribute in question and the endorsement as inputs.   

Recall that in private-public-key cryptography, information encrypted by a private key can only be decrypted using the corresponding public key. This method can easily be used to verify the authenticity of the information as only the holder of the private key could have encrypted it. The functions `setEncryptionPublicKey` and `setSigningPublicKey` allow the owner to create and update the public keys used for encryption and signing. 

The `kill` function introduces a new concept, the ability to kill a contract and prevent further actions on it. `suicide(address)` will kill the current contract and send all the funds it holds to the specified address. In the above contract, `kill` will dispose of the smart identity and transfer all funds to the owner of the contract. It can only be called by the owner of the contract.  

The functionality of the smart identities could further be improved by creating a central registry of contracts. This public registry can be used by other contracts to check if an identity is valid using a modifier. Ideally this registry should be owned by a multi-sig contract.

## Language resources 

### Docs and tutorials  

* [Ethereum wiki tutorial](https://github.com/ethereum/wiki/wiki/Solidity-Tutorial)
* [Solidity FAQ - Ethereum forum](https://forum.ethereum.org/discussion/1460/solidity-faq)
* [The Solidity Programming Language](https://github.com/ethereum/wiki/wiki/The-Solidity-Programming-Language)
* [Ethereum ÐΞVcon-0: Solidity, Vision and Roadmap - YouTube Video](https://www.youtube.com/watch?v=DIqGDNPO5YM)
* [Dapps for beginners](https://dappsforbeginners.wordpress.com/)
* [String utilities](https://github.com/Arachnid/solidity-stringutils)  
* [Solidity by example](https://github.com/raineorshine/solidity-by-example)
* [Solidity tutorials](https://ethereumbuilders.gitbooks.io/guide/content/en/solidity_tutorials.html)

