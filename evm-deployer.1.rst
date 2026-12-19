..
   SPDX-License-Identifier: AGPL-3.0-or-later

   ----------------------------------------------------------------------
   Copyright © 2024, 2025  Pellegrino Prevete

   All rights reserved
   ----------------------------------------------------------------------

   This program is free software: you can redistribute it and/or modify
   it under the terms of the GNU Affero General Public License as published by
   the Free Software Foundation, either version 3 of the License, or
   (at your option) any later version.

   This program is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU Affero General Public License for more details.

   You should have received a copy of the GNU Affero General Public License
   along with this program.  If not, see <https://www.gnu.org/licenses/>.

.. role:: man(strong)
.. role:: command(strong)
.. role:: subcommand(strong)

==============
evm-deployer
==============

--------------------------------------------------------------------------------
Ethereum Virtual Machine compatible networks Solidity smart contracts deployer
--------------------------------------------------------------------------------
:Version: evm-deployer |version|
:Manual section: 1

Synopsis
========

:command:`evm-deployer` *[options]* *contract_file*

Description
===========

Solidity smart contracts deployer for Ethereum
Virtual Machine (EVM) compatible blockchain networks
written with the EVM toolchain.

It tightly integrates with EVM Wallet and EVM
Contracts Tools.

The deployer supports directly building the input
sources as well as publishing them on the
cross-network, network-neutral,
on-chain EVM Contracts' Source Index.

No silly per-network explorer verification
anymore.

Networks
========

The list of supported networks can be
consulted using *evm-chains-info*.

Options
=======

-o contract-output-file

  Where to save a JSON representing
  the contract object resulting from
  the deployment. Specify only when
  deploying a single contract.

-x tx-deployment-output-file

  Where to save a JSON representing
  the transaction object resulting from
  the deployment. Specify only when
  deploying a single contract.

-P

  Publishes the contract's source
  on the on-chain, network-neutral,
  network-independent, uncensorable
  EVM Contracts Source Index.


Contract options
=================
-A contract-abi

  Contract ABI. Specify only when
  deploying a single contract.

-B contract-bytecode

  Contract bytecode. Specify only
  when deploying a single contract.

-O contract-compiler-output

  Contract compiler output. Specify
  only when deploying a single contract.


Compiler options
==================

-b compiler-backend

  It can be *solc* or *hardhat*.
  It will be the same for all the
  input contracts.


-C solc-version

  Solc version. It will be the same
  for all input contracts.

  
-e evm-version

  EVM version. It will be the same
  for all input contracts.


Credentials options
=====================

-N wallet-name

  EVM wallet name.


-w wallet-path

  Wallet path.


-p wallet-password

  Wallet password.


-s wallet-seed

  Wallet seed path.


-k api-key-path

  Etherscan-like service key.


LibEVM options
===================

-n network

  EVM network name.


-r retries-max

  Maximum number of retries before
  failing.


-T call-timeout

  Maximum number of milliseconds before
  declaring the deploying failed.


-R rpc-selection

  Target network RPC selection method.


Application options
=====================

-W cache-dir

  Work directory.


-h

  Display help.


-c

  Enable color output.


-v

  Enable verbose output.


Copyright
=========

Copyright Pellegrino Prevete. AGPL-3.0.

See also
========

:man:`evm-wallet`

  Ethereum Virtual Machine (EVM) compatible
  networks' cryptocurrency wallet.

:man:`evm-contract-call`

  Runs smart contract functions as if they were
  normal programs.


:man:`solidity-compiler`

  Easy to use, easy to write GNU Bash Solidity Compiler
  with *solc* and *hardhat* backends.


.. include:: variables.rst
