
## This page explains how climate control actions are handled by the Volkswagen backend and how this behavior is reflected in the Home Assistant Volkswagen Connect integration.

## Overview

Climate control operations are not executed in a single step. Instead, the Volkswagen backend requires two separate API requests:
1. Set the target temperature
1. Start or stop the climate (air conditioning / heating) system

Because these operations are handled asynchronously by Volkswagen’s servers, state updates are not immediate.

## Why updates are delayed

Due to architectural limitations in the Volkswagen backend:
* Climate-related commands are processed with a delay
* The backend does not immediately return updated state values
* Status updates may take several seconds (or longer) to propagate

As a result, Home Assistant cannot instantly confirm that a change has taken effect.

## How the integration handles this

To provide a usable experience despite backend delays, the integration implements the following behavior:
* Commands are sent optimistically when accepted by the API
* A coordinator refresh is triggered after command execution
* State values are updated only after the backend confirms successful execution

If an API call fails, the previous state is retained.


## Important implications for users

* Setting a temperature does not automatically start climate control
* Starting or stopping climate control does not change the stored temperature
* Temporary mismatches between the UI state and the vehicle state are expected

This behavior is a limitation of the Volkswagen backend and cannot be avoided by the integration.


## Troubleshooting

If climate values do not update as expected:
* Wait a short period and allow the next coordinator refresh to complete
* Enable debugging mode and verify that both temperature and climate commands were sent successfully
* Check logs for API errors or validation messages


## Summary

Climate control in the Volkswagen Connect integration requires multiple backend operations and delayed state propagation. Changes will only appear once Volkswagen’s servers have processed and confirmed the requested actions.

This behavior is expected and does not indicate a malfunction of the integration.