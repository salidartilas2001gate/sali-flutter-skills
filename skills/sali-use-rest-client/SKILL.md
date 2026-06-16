---
name: sali-use-rest-client
description: Use the RestClientDio for network requests instead of the http package. Use when you need to fetch from or send data to the backend API.
---

# `sali-use-rest-client`

## Overview
This project does NOT use the standard `http` package directly. Instead, it uses a custom `RestClient` interface implemented via `RestClientDio` (which uses the `dio` package under the hood). This client automatically handles Bearer token injection, Base URL configuration via `EnvironmentStore`, and standardized error throwing via `RestClientException`.

## How to use RestClient

1. **Never instantiate `Dio` or `http` directly in your features.**
2. Repositories must receive `RestClient` via their constructor.
3. Repositories are registered in `Dependencies` and provided to the app via `DependenciesScope`.
4. Use standard methods `.get()`, `.post()`, `.put()`, `.patch()`, `.delete()`.

## Examples

### 1. Creating a new Repository

```dart
import 'package:t_ilim/core/utils/rest_client/rest_client.dart';
import 'package:t_ilim/core/utils/rest_client/src/exception/network_exception.dart';

class ShopRepository {
  final RestClient restClient;

  ShopRepository({required this.restClient});

  Future<List<Map<String, dynamic>>> getItems() async {
    try {
      final response = await restClient.get<List<dynamic>>('/v1/shop/items');
      return response?.cast<Map<String, dynamic>>() ?? [];
    } catch (e) {
      // Errors are already intercepted and thrown as RestClientException
      rethrow;
    }
  }

  Future<void> purchaseItem(String itemId) async {
    await restClient.post(
      '/v1/shop/purchase',
      body: {'item_id': itemId},
    );
  }
}
```

### 2. Registering in Dependencies
See `flutter-apply-architecture-best-practices` on how to add this repository to `DependenciesScope`.

### Important Rules
- Always define expected response types when calling RestClient, e.g., `restClient.get<Map<String, dynamic>>`.
- DO NOT manually read SharedPreferences to inject tokens; `InitializationProcessor` already configured the Dio Interceptor for this.
- If an API request fails, catch the error in your ViewModel and handle it via `_errorMessage = e.toString(); notifyListeners();`.
