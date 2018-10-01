## Problem
If you try to mock a instance of non-singleton service that is retrieved with parameters, the ServiceSupplier try every time to search constructors by reflection from the original Implementation to instance with the appropriate supplier. As Implementation is a non-modifiable attribute there is no way to replace the implementation with any mock.

## Solution
1. Make the ServiceSupplier modifiable in repository if its final
```Java
(...)
public enum Repository implements ServiceRepository{
	(...)	
	MYSERVICE(MyServiceAdapter.class,MyServiceAdapterImpl.class)
	(...)	
	;
	(...)	
	private ServiceSupplier serviceSupplier;
	(...)
	<T> Repository(final Class<T> _adapter,final boolean _singleton,final Class<? extends T> _implementation,final Object... _args){
		this.serviceSupplier=DefaultServiceSupplier.builder(_adapter)
									.name(name())
									.singleton(_singleton)
									.implementation(_implementation)
									.args(_args)
								.build();
	}
	(...)
	@Override
	public ServiceSupplier getServiceSupplier() {
		return this.serviceSupplier;
	}
	public void setServiceSupplier(final ServiceSupplier _serviceSupplier) {
		this.serviceSupplier=_serviceSupplier;
	}
(...)
}
```
2. Before executing test replace the current service supplier with a new one that has the mock as implementation with the same constructor parameters.
```Java
(...)
Repository.MYSERVICE.setServiceSupplier(DefaultServiceSupplier.builder(MyServiceAdapter.class)
									.name(Repository.MYSERVICE.name())
									.implementation(MyServiceAdapterImpl.class)
								.build());
(...)
```