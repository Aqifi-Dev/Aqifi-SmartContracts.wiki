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