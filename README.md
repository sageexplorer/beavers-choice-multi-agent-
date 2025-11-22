# Munder Difflin Paper Company Multi-Agent System

## Project Overview

This project implements a multi-agent system for Munder Difflin Paper Company to automate core business operations including inventory management, quote generation, and order processing. The system uses the `smolagents` framework to create specialized agents that coordinate through an orchestrator to handle customer requests efficiently.

## System Architecture

The system follows an **orchestration pattern** with four specialized agents:

1. **Orchestrator Agent**: Acts as the central coordinator, analyzing customer requests and routing them to the appropriate specialized agent
2. **Inventory Agent**: Handles inventory checks, reorder needs, and supplier delivery estimates
3. **Quoting Agent**: Creates quotes, references past orders, and calculates pricing with bulk discounts
4. **Order Agent**: Processes sales transactions, creates stock orders, and generates financial reports

![Agent Workflow](agentic_workflow.png)

### Key Architectural Features:

- **Centralized Orchestration**: All customer requests go through the orchestrator for proper routing
- **Specialized Agents**: Each agent has specific responsibilities and tools
- **Tool-Based Implementation**: Agents use tools to perform discrete operations on the database
- **Database Integration**: SQLite database stores inventory, transactions, and quote history

## Agent Details

### OrchestratorAgent

- **Role**: Analyzes customer requests and delegates to specialized agents
- **Responsibilities**: 
  - Determine request intent (inventory check, quote, or order)
  - Route to the appropriate specialized agent
  - Provide context for specialized agents

### InventoryAgent

- **Role**: Handles all inventory-related operations
- **Tools**:
  - `check_inventory`: Checks stock level for a specific item
  - `get_available_inventory`: Gets all available inventory
  - `check_supplier_delivery`: Calculates delivery dates based on order quantity
  - `check_reorder_needed`: Determines if an item needs reordering

### QuotingAgent

- **Role**: Creates quotes and calculates pricing
- **Tools**:
  - `retrieve_past_quotes`: Searches historical quotes for reference
  - `check_current_balance`: Gets current company cash balance
  - `calculate_bulk_discount`: Applies appropriate discounts based on quantity

### OrderAgent

- **Role**: Processes transactions and generates reports
- **Tools**:
  - `create_sales_transaction`: Records sales in the database
  - `create_stock_order`: Places orders for new inventory
  - `generate_report`: Creates financial reports

## Implementation Details

### Database Structure

- `inventory`: Stores information about paper products
- `transactions`: Records all sales and stock orders
- `quotes`: Stores historical quote data
- `quote_requests`: Stores incoming customer requests

### Fuzzy Matching for Inventory

The system implements fuzzy matching for inventory items to handle cases where exact item names aren't found:

```python
# First try exact match
stock_info = get_stock_level(item_name, as_of_date)
stock_level = int(stock_info["current_stock"].iloc[0])

# If not found, try fuzzy matching
if stock_level == 0:
    # Look for partial matches
    for _, item in inventory_df.iterrows():
        db_item_name = item["item_name"].lower()
        request_item = item_name.lower()
        
        # Check for common paper types
        for paper_type in ["paper", "cardstock", "glossy", "matte", "recycled", "colored"]:
            if paper_type in request_item and paper_type in db_item_name:
                # Found a match
```

### Synthetic Inventory Handling

When no inventory is found, the system generates a synthetic inventory with default values to maintain system responsiveness:

```python
# If inventory is empty, create a synthetic one
if not inventory:
    synthetic_inventory = {}
    for _, item in inventory_df.iterrows():
        synthetic_inventory[item["item_name"]] = 0
    return synthetic_inventory
```

### Processing Flow

1. Customer request is received with a date
2. Orchestrator analyzes the request and routes to a specialized agent
3. Specialized agent processes the request using its tools
4. Response is returned to the customer
5. Financial and inventory state is updated

## Test Results

Our implementation successfully handled the test scenarios in `quote_requests_sample.csv`:

- Successfully processed multiple order requests
- Provided appropriate responses when items were unavailable
- Maintained accurate cash balance and inventory tracking
- Generated consistent financial reports

### Key Metrics:

- **Processed Requests**: 20/20 (100%)
- **Cash Balance Changes**: Multiple transactions affecting cash balance
- **Orders Fulfilled**: Multiple orders successfully processed
- **Reasons for Unfulfilled Orders**: Insufficient stock, items not in inventory, delivery dates after required date

## Challenges & Solutions

1. **Item Name Matching**
   - **Challenge**: Customer requests often use different terminology than database records
   - **Solution**: Implemented fuzzy matching logic to find similar items

2. **Inventory Not Found**
   - **Challenge**: Some inventory queries returned empty results
   - **Solution**: Created synthetic inventory and default pricing for unknown items

3. **Transaction Coordination**
   - **Challenge**: Ensuring stock levels are updated correctly after transactions
   - **Solution**: Implemented transactional integrity in database operations

4. **Date Handling**
   - **Challenge**: Different date formats in requests
   - **Solution**: Standardized date extraction and processing

## Running the System

1. Ensure dependencies are installed:
   ```
   pip install -r requirements.txt
   ```

2. Set up environment variables:
   ```
   OPENAI_API_KEY=your_api_key_here
   ```

3. Run the test scenarios:
   ```python
   python project_starter.py
   ```

4. Review the output in `test_results.csv`
