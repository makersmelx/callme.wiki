# API reference

## 1. Models

## Name

```typescript
{
  ssml: string // the ssml content of the name
  language: string // language of the ssml audio
  ssmlGender: string // gender of voice of the ssml audio
  audio: string // url to the ssml audio file
  text: string // how the name will be displayed
}
```
## 2. URLS
### GET		<u>/users/:username</u>
- #### GET
  - ##### Description
    
  
  return the profile of the user
  
  - ##### Parameter
    
  -  username: string
    
  - ##### Response
    - Status 200
    ```typescript
    {
      username: string, // username
      options: Object, // options
      names: Name[], // Name array
    }
    ```
    - Status 404
    ```
    "Data Not found"
    ```

### POST/PUT		<u>/users/</u>

- #### Post

  - ##### Description

    update the profile of the user

  - ##### Parameter

    - body

    ```typescript
    {
      username: string, // username
      password: string, // encrypted by SHA256
      options: Object, // options
      names: {
        firstName: Name,
        lastName: Name,
        midName: Name,
        suffix: Name,
      }
    }
    ```

  - ##### Response

    - Status 200

    ```typescript
    "OK"
    ```
    
    - Status 403

    ```
    "Unauthorized"
    ```

    - Status 404

    ```
    "Data Not found"
    ```

- #### PUT

  - ##### Description

    update the profile of the user

  - ##### Parameter

    - body: 

      ```typescript
      {
        username: string, // username
        password: string, // encrypted by SHA256
        options: Object, // options
        names: {
          firstName: Name,
          lastName: Name,
          midName: Name,
          suffix: Name,
        }
      }
      ```

      

  - ##### Response

    - Status 200

    ```typescript
    "OK"
    ```

    - Status 403

    ```
    "Unauthorized"
    ```
    - Status 404
    ```
    "Data Not found"
    ```